pipeline { 
    agent any

    environment {
        APP_NAME = 'new-app'
        REPO_URL = "https://github.com/malakashour206/jenkins-repo-multibranch.git"
    }

    stages {
        stage('Getting Repo files') {
            steps {
                git branch: "${GIT_BRANCH}", credentialsId: 'GitHub-token', url: "${REPO_URL}"
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    sh """
                        docker build -t ${APP_NAME}:${BUILD_NUMBER} .
                    """
                }
            }
        }

      stage('Push Docker Image') {
    steps {
        script {
            def dockerRepo

            if (env.BRANCH_NAME == 'dev') {
                dockerRepo = 'new-app-dev'
            } 
            else if (env.BRANCH_NAME == 'stg') {
                dockerRepo = 'new-app-stg'
            } 
            else if (env.BRANCH_NAME == 'prod') {
                dockerRepo = 'new-app-prod'
            } 
            else {
                error "Unsupported branch: ${env.BRANCH_NAME}"
            }

            withCredentials([
                usernamePassword(
                    credentialsId: 'Docker-token',
                    usernameVariable: 'DOCKER_USERNAME',
                    passwordVariable: 'DOCKER_PASSWORD'
                )
            ]) {
                sh """
                    echo "\$DOCKER_PASSWORD" | docker login -u "\$DOCKER_USERNAME" --password-stdin

                    docker tag ${APP_NAME}:${BUILD_NUMBER} \$DOCKER_USERNAME/${dockerRepo}:${BUILD_NUMBER}

                    docker push \$DOCKER_USERNAME/${dockerRepo}:${BUILD_NUMBER}
                """
            }
        }
    }
}

        stage('Run Docker Container') {
            steps {
                script {
                    sh """
                        docker run -p 5001:5001 --name "${APP_NAME}"-"main"-${BUILD_NUMBER} -d ${APP_NAME}:${BUILD_NUMBER}
                        docker ps
                    """
                }
            }
        }
    }
}
