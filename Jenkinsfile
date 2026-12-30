// ═════════════════════════════════════════════════════════════════════════════
//  RuoYi-Cloud CI/CD 流水线（支持按服务模块构建）
//  链路：拉代码 → Maven 构建 → 复制产物 → 构建推送镜像 → K8s 滚动更新
// ═════════════════════════════════════════════════════════════════════════════

// ── 服务清单 ────────────────────────────────────────────────────────────────
//  jarCheck: 该服务是否有 jar 产物需要校验（ruoyi-nginx 是前端，无 jar）
def SERVICES = [
    [name: 'ruoyi-gateway', ctx: 'ruoyi/gateway',        deploy: 'ruoyi-gateway',        container: 'ruoyi-gateway',        jarCheck: true],
    [name: 'ruoyi-auth',    ctx: 'ruoyi/auth',           deploy: 'ruoyi-auth',           container: 'ruoyi-auth',           jarCheck: true],
    [name: 'ruoyi-system',  ctx: 'ruoyi/modules/system', deploy: 'ruoyi-modules-system', container: 'ruoyi-modules-system', jarCheck: true],
    [name: 'ruoyi-nginx',   ctx: 'ruoyi-ui',             deploy: 'ruoyi-nginx',          container: 'ruoyi-nginx',          jarCheck: false],
]

// ── 按 BUILD_SERVICE 过滤出本次要处理的服务 ─────────────────────────────────
def pickServices(all, choice) {
    if (!choice || choice == 'ALL') return all
    def list = all.findAll { it.name == choice }
    if (list.isEmpty()) {
        throw new RuntimeException("未匹配到服务: ${choice}。可选: ALL / " +
            all.collect { it.name }.join(' / '))
    }
    return list
}

pipeline {
    agent any

    options {
        timestamps()
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
        timeout(time: 60, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    parameters {
        string(name: 'GIT_URL',        defaultValue: 'git@github.com:hugo11032/ruoyi-cloud.git')
        string(name: 'GIT_BRANCH',     defaultValue: '*/master')
        string(name: 'GIT_CRED',       defaultValue: 'github-pvt')

        // ★ 新增：选择要构建的服务模块
        choice(name: 'BUILD_SERVICE',
            choices: ['ALL', 'ruoyi-gateway', 'ruoyi-auth', 'ruoyi-system', 'ruoyi-nginx'],
            description: '选择要构建/部署的服务模块（ALL=全部）。多选需改用 string 参数 + 逗号分隔。')

        string(name: 'HARBOR_URL',     defaultValue: '192.168.203.120:80')
        string(name: 'HARBOR_PROJECT', defaultValue: 'ruoyi-cloud')
        string(name: 'HARBOR_CRED',    defaultValue: 'harbor-passport')

        string(name: 'KUBE_NAMESPACE', defaultValue: 'ry')
        booleanParam(name: 'DO_DEPLOY', defaultValue: true)
    }

    environment {
        MVN        = '/usr/share/maven/bin/mvn'
        MAVEN_OPTS = '-Xmx512m -XX:+UseSerialGC'
    }

    stages {

        stage('拉取代码') {
            steps {
                checkout([$class: 'GitSCM',
                    branches: [[name: "${params.GIT_BRANCH}"]],
                    userRemoteConfigs: [[
                        url: "${params.GIT_URL}",
                        credentialsId: "${params.GIT_CRED}"
                    ]],
                    extensions: [
                        [$class: 'CloneOption', shallow: true, depth: 1, noTags: true, timeout: 30],
                        [$class: 'CleanCheckout']
                    ]
                ])
            }
        }

        stage('计算镜像 tag') {
            steps {
                script {
                    def sha   = sh(script: 'git rev-parse --short=7 HEAD', returnStdout: true).trim()
                    def dirty = sh(script: 'git status --porcelain | head -1 || true', returnStdout: true).trim()
                    env.IMAGE_TAG = sha + (dirty ? '-dirty' : '') + '-' + env.BUILD_NUMBER
                    echo "本次镜像 tag: ${env.IMAGE_TAG}"
                }
            }
        }

        stage('Maven 构建') {
            steps {
                // 仍构建全部模块：RuoYi-Cloud 模块间有依赖（auth → api-system 等），
                // 跳过容易踩依赖坑。如确实要省时间，可改用 -pl/-am 并自行验证依赖闭包。
                sh "${MVN} -B -DskipTests -Ddocker.skip=true clean package"
            }
        }

        stage('复制产物到 Docker 目录') {
            steps {
                dir('docker') {
                    script {
                        def targets = pickServices(SERVICES, params.BUILD_SERVICE)
                        echo "本次目标服务: " + targets.collect { it.name }.join(', ')

                        sh 'bash copy.sh'
                        echo "=== 校验关键产物 ==="
                        for (svc in targets) {
                            if (!svc.jarCheck) {
                                echo "跳过 jar 校验（非 jar 服务）: ${svc.name}"
                                continue
                            }
                            sh """
                                set -e
                                echo "── 校验 ${svc.name} ──"
                                ls -l ${svc.ctx}/jar/*.jar
                            """
                        }
                    }
                }
            }
        }

        stage('构建并推送镜像') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: "${params.HARBOR_CRED}",
                    usernameVariable: 'HARBOR_USER',
                    passwordVariable: 'HARBOR_PASS')]) {
                    dir('docker') {
                        sh '''
                            set -e
                            echo "$HARBOR_PASS" | docker login "$HARBOR_URL" -u "$HARBOR_USER" --password-stdin
                        '''
                        script {
                            def targets = pickServices(SERVICES, params.BUILD_SERVICE)
                            for (svc in targets) {
                                def image  = "${params.HARBOR_URL}/${params.HARBOR_PROJECT}/${svc.name}:${env.IMAGE_TAG}"
                                def latest = "${params.HARBOR_URL}/${params.HARBOR_PROJECT}/${svc.name}:latest"
                                echo "── 构建 ${svc.name} ──"
                                sh """
                                    set -e
                                    docker build -t ${image} -f ${svc.ctx}/Dockerfile ${svc.ctx}
                                    docker tag  ${image} ${latest}
                                    docker push ${image}
                                    docker push ${latest}
                                    echo "✅ ${svc.name} → ${image}"
                                """
                            }
                        }
                        sh 'docker logout "$HARBOR_URL" || true'
                    }
                }
            }
        }

        stage('K8s 滚动更新') {
            when { expression { return params.DO_DEPLOY } }
            steps {
                script {
                    def targets = pickServices(SERVICES, params.BUILD_SERVICE)
                    def updated = []
                    try {
                        for (svc in targets) {
                            def image = "${params.HARBOR_URL}/${params.HARBOR_PROJECT}/${svc.name}:${env.IMAGE_TAG}"
                            echo "── 更新 ${svc.deploy} ──"

                            sh """
                                set -e
                                echo -n "更新前镜像: "
                                kubectl -n ${params.KUBE_NAMESPACE} get deployment ${svc.deploy} \\
                                  -o jsonpath='{.spec.template.spec.containers[0].image}'; echo
                            """
                            sh """
                                set -e
                                kubectl -n ${params.KUBE_NAMESPACE} set image \\
                                  deployment/${svc.deploy} \\
                                  ${svc.container}=${image}
                            """
                            updated << svc.deploy

                            sh """
                                set -e
                                kubectl -n ${params.KUBE_NAMESPACE} rollout status \\
                                  deployment/${svc.deploy} --timeout=300s
                            """
                        }
                    } finally {
                        env.UPDATED_DEPLOYS = updated.join(',')
                    }
                    echo "✅ 已更新的 Deployment: ${env.UPDATED_DEPLOYS}"
                }
            }
        }
    }

    post {
        failure {
            script {
                if (params.DO_DEPLOY && env.UPDATED_DEPLOYS) {
                    echo "⚠️ 发布失败，回滚: ${env.UPDATED_DEPLOYS}"
                    for (d in env.UPDATED_DEPLOYS.split(',')) {
                        if (d?.trim()) {
                            sh "kubectl -n ${params.KUBE_NAMESPACE} rollout undo deployment/${d.trim()} || true"
                        }
                    }
                }
            }
        }
        always {
            sh 'docker logout "$HARBOR_URL" 2>/dev/null || true'
            sh 'docker image prune -f || true'
        }
    }
}
