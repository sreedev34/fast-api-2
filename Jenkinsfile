
pipeline {
    agent any

    environment {
        DOCKER_CREDENTIALS_ID = 'docker-cred'
        DOCKER_IMAGE          = 'sreedev34/fast-api-2-app'
        SONAR_SERVER_NAME     = 'sonarqube_env'
        SONAR_SCANNER_TOOL    = 'sonar-scanner'
        GIT_CREDENTIALS_ID    = 'github-cred'
        MANIFEST_REPO         = 'https://github.com/sreedev34/fast-api-2.git'
        MANIFEST_BRANCH       = 'main'
    }

    stages {

        stage('Checkout Source Code') {
            steps {
                checkout scm
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool "${SONAR_SCANNER_TOOL}"

                    withSonarQubeEnv("${SONAR_SERVER_NAME}") {
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                            -Dsonar.projectKey=fast-api-2-key \
                            -Dsonar.projectName=fast-api-2-project \
                            -Dsonar.sources=. \
                            -Dsonar.exclusions=**/venv/**,**/.venv/**,**/__pycache__/**,**/.pytest_cache/**,static/**
                        """
                    }
                }
            }
        }

        stage('Build & Push Docker Image') {
            steps {
                script {
                    withCredentials([
                        usernamePassword(
                            credentialsId: "${DOCKER_CREDENTIALS_ID}",
                            usernameVariable: 'DOCKER_USER',
                            passwordVariable: 'DOCKER_PASS'
                        )
                    ]) {
                        sh """
                            echo "\$DOCKER_PASS" | docker login -u "\$DOCKER_USER" --password-stdin

                            docker build \
                                -t ${DOCKER_IMAGE}:${env.BUILD_NUMBER} \
                                -t ${DOCKER_IMAGE}:latest .

                            docker push ${DOCKER_IMAGE}:${env.BUILD_NUMBER}
                            docker push ${DOCKER_IMAGE}:latest

                            docker logout
                        """
                    }
                }
            }
        }

        stage('Update Manifest Repo') {
            steps {
                dir('manifest-workspace') {

                    withCredentials([
                        usernamePassword(
                            credentialsId: "${GIT_CREDENTIALS_ID}",
                            usernameVariable: 'GH_USER',
                            passwordVariable: 'GH_TOKEN'
                        )
                    ]) {

                        sh """
                            if [ ! -d .git ]; then
                                git clone https://\${GH_USER}:\${GH_TOKEN}@github.com/sreedev34/fast-api-2.git .
                            else
                                git remote set-url origin https://\${GH_USER}:\${GH_TOKEN}@github.com/sreedev34/fast-api-2.git
                            fi

                            git fetch origin ${MANIFEST_BRANCH}
                            git checkout ${MANIFEST_BRANCH}
                            git reset --hard origin/${MANIFEST_BRANCH}

                            sed -i '/name: fast-api-2/{n;s|image:.*|image: ${DOCKER_IMAGE}:${env.BUILD_NUMBER}|}' k8s/Deployment.yaml

                            git config user.name "sreedev34"
                            git config user.email "sreedevpattiam@gmail.com"

                            git add k8s/Deployment.yaml

                            if ! git diff --cached --quiet; then
                                git commit -m "chore(manifest): update fast-api-2 image tag to ${env.BUILD_NUMBER} [skip ci]"
                                git push origin ${MANIFEST_BRANCH}
                            else
                                echo "No manifest changes detected. Skipping commit."
                            fi
                        """
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully! Docker image built, pushed, and manifest repo updated.'
        }

        failure {
            echo 'Pipeline failed. Please review the stage logs above.'
        }
    }
}
