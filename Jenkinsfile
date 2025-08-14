pipeline {
    agent any
    tools {
        maven 'maven-3.8.6'
        jdk 'JDK-17'
    }
    environment {
        GIT_URL = 'https://gitlab.com/imaneabdel77/repo-name.git'
        GIT_CREDENTIALS = 'Tokengitlab'
        GIT_BRANCH = 'main'
        DOCKER_REGISTRY = 'registry.gitlab.com'
        IMAGE_NAME = "${DOCKER_REGISTRY}/imaneabdel77/repo-name/image-name"
        IMAGE_TAG = "${BUILD_NUMBER}"
        DOCKER_CREDENTIALS = 'Tokengitlab'
        SONARQUBE_SERVER = 'SonarQubeServer'
        OPENSHIFT_PROJECT = 'imaneabdel77-dev'
        OPENSHIFT_SERVER = 'https://api.rm1.0a51.p1.openshiftapps.com:6443'
        OPENSHIFT_CREDENTIALS = 'openshift-creds'
        APP_NAME = 'projet1devsecops'
        APP_NAME_STAGING = "${APP_NAME}-staging"
        APP_NAME_PRODUCTION = "${APP_NAME}-production"
        APP_PORT = '9092'

        APP_URL_STAGING = "https://${APP_NAME_STAGING}-${OPENSHIFT_PROJECT}.apps.rm1.0a51.p1.openshiftapps.com"
        APP_URL_PRODUCTION = "https://${APP_NAME_PRODUCTION}-${OPENSHIFT_PROJECT}.apps.rm1.0a51.p1.openshiftapps.com"

        PRODUCTION_MANIFESTS_PATH = 'openshift-deploy/production'
        STAGING_MANIFESTS_PATH = 'openshift-deploy/staging'
    }
    stages {
        stage('Checkout') {
            steps {
                git branch: "${GIT_BRANCH}", credentialsId: "${GIT_CREDENTIALS}", url: "${GIT_URL}"
                script {
                    env.GIT_COMMIT = sh(returnStdout: true, script: 'git rev-parse HEAD').trim()
                    env.GIT_BRANCH = sh(returnStdout: true, script: 'git rev-parse --abbrev-ref HEAD').trim()
                }
            }
        }
        stage('Build Application') {
            steps {
                sh 'mvn clean package -DskipTests'
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
        stage('Unit Tests') {
            steps {
                sh 'mvn test -Dspring.profiles.active=test'
            }
            post {
                always {
                    junit testResults: 'target/surefire-reports/*.xml', allowEmptyResults: true
                }
            }
        }
        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv("${SONARQUBE_SERVER}") {
                    sh """
                        mvn sonar:sonar \
                            -Dsonar.projectKey=projet1devsecops \
                            -Dsonar.projectName='Projet1DevSecOps' \
                            -Dsonar.projectVersion=${BUILD_NUMBER}
                    """
                }
            }
        }
        stage('Build & Push Docker Image') {
            steps {
                script {
                    def dockerAvailable = sh(script: 'command -v docker', returnStatus: true) == 0
                    if (!dockerAvailable) {
                        error "Docker n'est pas disponible sur cet agent Jenkins"
                    }
                }
                withCredentials([usernamePassword(credentialsId: "${DOCKER_CREDENTIALS}", usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh """
                        docker build -t ${IMAGE_NAME}:${IMAGE_TAG} --build-arg GIT_COMMIT=${GIT_COMMIT} --build-arg BUILD_NUMBER=${BUILD_NUMBER} .
                        docker tag ${IMAGE_NAME}:${IMAGE_TAG} ${IMAGE_NAME}:latest
                        echo \$DOCKER_PASS | docker login ${DOCKER_REGISTRY} --username \$DOCKER_USER --password-stdin
                        docker push ${IMAGE_NAME}:${IMAGE_TAG}
                        docker push ${IMAGE_NAME}:latest
                        echo "Image poussée: ${IMAGE_NAME}:${IMAGE_TAG}"
                    """
                }
            }
        }
        stage('Security Scan - Trivy') {
            steps {
                script {
                    echo "Scan de sécurité avec Trivy..."
                    sh """
                        docker pull aquasec/trivy:latest
                        docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy image --exit-code 1 --severity HIGH,CRITICAL ${IMAGE_NAME}:${IMAGE_TAG} || true
                    """
                }
            }
        }
        stage('Prepare Manifests') {
            steps {
                script {
                    echo "Préparation des manifests avec la nouvelle image..."
                    sh """
                        sed -i.bak 's|image: .*|image: ${IMAGE_NAME}:${IMAGE_TAG}|g' ${STAGING_MANIFESTS_PATH}/04-deployment-staging.yaml
                        sed -i.bak 's|image: .*|image: ${IMAGE_NAME}:${IMAGE_TAG}|g' ${PRODUCTION_MANIFESTS_PATH}/04-deployment-production.yaml
                        echo "   Staging: ${IMAGE_NAME}:${IMAGE_TAG}"
                        echo "   Production: ${IMAGE_NAME}:${IMAGE_TAG}"
                    """
                }
            }
        }
        stage('Deploy to Staging') {
            steps {
                withCredentials([string(credentialsId: "${OPENSHIFT_CREDENTIALS}", variable: 'OC_TOKEN')]) {
                    sh """
                        echo "Déploiement en staging..."
                        OC_CMD=\$(command -v oc || echo "./oc")
                        \$OC_CMD login ${OPENSHIFT_SERVER} --token=\$OC_TOKEN --insecure-skip-tls-verify=true
                        \$OC_CMD project ${OPENSHIFT_PROJECT}
                        \$OC_CMD apply -f ${STAGING_MANIFESTS_PATH}/
                        \$OC_CMD rollout status deployment/${APP_NAME_STAGING} --timeout=300s
                    """
                }
            }
        }
        stage('OWASP ZAP Security Scan') {
            steps {
                script {
                    echo "Analyse de sécurité OWASP ZAP sur l'environnement Staging..."
                    sh """
                        docker pull owasp/zap2docker-stable
                        docker run --rm -v \$(pwd):/zap/wrk/:rw \
                            owasp/zap2docker-stable zap-baseline.py \
                            -t ${APP_URL_STAGING} \
                            -r zap_report.html || true
                    """
                    archiveArtifacts artifacts: 'zap_report.html', fingerprint: true
                }
            }
        }
        stage('Deploy to Production') {
            steps {
                input message: 'Déployer en production?', ok: 'Déployer', submitterParameter: 'DEPLOYER_USER'
                withCredentials([string(credentialsId: "${OPENSHIFT_CREDENTIALS}", variable: 'OC_TOKEN')]) {
                    sh """
                        OC_CMD=\$(command -v oc || echo "./oc")
                        \$OC_CMD login ${OPENSHIFT_SERVER} --token=\$OC_TOKEN --insecure-skip-tls-verify=true
                        \$OC_CMD project ${OPENSHIFT_PROJECT}
                        \$OC_CMD apply -f ${PRODUCTION_MANIFESTS_PATH}/
                        \$OC_CMD rollout status deployment/${APP_NAME_PRODUCTION} --timeout=300s
                        echo "Production déployée!"
                    """
                }
            }
        }
    }
    post {
        success {
            echo """
            ✅ ========================================
            PIPELINE TERMINÉ AVEC SUCCÈS !
            Staging: ${APP_URL_STAGING}
            Production: ${APP_URL_PRODUCTION}
            Commit: ${GIT_COMMIT}
            ========================================
            """
        }
        failure {
            echo """
            ❌ ========================================
            PIPELINE ÉCHOUÉ !
            Vérifiez les logs ci-dessus
            ========================================
            """
        }
        unstable {
            echo """
            ⚠️ ========================================
            PIPELINE INSTABLE
            Quelques tests ont échoué
            ========================================
            """
        }
    }
}
