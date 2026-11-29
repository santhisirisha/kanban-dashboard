
pipeline {
    agent any

    environment {
        IMAGE_NAME = "santhisirisha/kanban-dashboard"
        CONTAINER_NAME = "kanban-dashboard"
        APP_PORT = "8081"
        PREVIOUS_IMAGE = ""
        DEPLOY_ATTEMPTED = "false"
    }

    stages {

        stage('Checkout Source') {
            steps {
                checkout scm
                echo 'Source code checkout successful!'
            }
        }

        stage('Docker Build and Tag') {
            steps {
                script {
                    def gitSha = sh(
                        script: 'git rev-parse --short HEAD',
                        returnStdout: true
                    ).trim()

                    env.IMAGE_TAG = "${env.BUILD_NUMBER}-${gitSha}"

                    echo "Building image: ${env.IMAGE_NAME}:${env.IMAGE_TAG}"
                }

                sh '''
                    docker build -f multi-stage-dockerfile -t $IMAGE_NAME:$IMAGE_TAG .
                '''
            }
        }

        stage('Registry Login and Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login \
                            -u "$DOCKER_USER" --password-stdin

                        docker push $IMAGE_NAME:$IMAGE_TAG

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to EC2') {
            steps {
                script {
                    env.PREVIOUS_IMAGE = sh(
                        script: "docker inspect --format='{{.Config.Image}}' ${env.CONTAINER_NAME} 2>/dev/null || true",
                        returnStdout: true
                    ).trim()

                    if (!env.PREVIOUS_IMAGE) {
                        env.PREVIOUS_IMAGE = "${env.IMAGE_NAME}:v1"
                    }

                    echo "Rollback image: ${env.PREVIOUS_IMAGE}"
                }

                sh '''
                    docker pull "$PREVIOUS_IMAGE"
                    docker pull "$IMAGE_NAME:$IMAGE_TAG"
                '''

                script {
                    env.DEPLOY_ATTEMPTED = 'true'
                }

                sh '''
                    docker rm -f $CONTAINER_NAME || true

                    docker run -d \
                        --name $CONTAINER_NAME \
                        --restart unless-stopped \
                        -p $APP_PORT:8080 \
                        $IMAGE_NAME:$IMAGE_TAG
                '''
            }
        }

        stage('Health Check') {
            steps {
                sh '''
                    for i in $(seq 1 12); do
                        if curl -fsS http://localhost:$APP_PORT/; then
                            echo "Health check passed!"
                            exit 0
                        fi

                        echo "Waiting for application..."
                        sleep 5
                    done

                    echo "Health check failed!"
                    exit 1
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: All pipeline stages completed!'
        }

        failure {
            echo 'FAILURE: Pipeline failed. Starting rollback.'

            script {
                if (env.DEPLOY_ATTEMPTED == 'true') {
                    sh '''
                        docker rm -f $CONTAINER_NAME || true

                        docker run -d \
                            --name $CONTAINER_NAME \
                            --restart unless-stopped \
                            -p $APP_PORT:8080 \
                            $PREVIOUS_IMAGE
                    '''

                    echo "Rollback attempted using $PREVIOUS_IMAGE"
                } else {
                    echo 'Deployment was not attempted. No rollback required.'
                }
            }
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
