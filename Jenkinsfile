
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo 'GitHub source code downloaded successfully'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t kanban-dashboard:${BUILD_NUMBER} .'
            }
        }
    }

    post {
        success {
            echo 'Kanban application build completed successfully'
        }
        failure {
            echo 'Pipeline build failed. Check the console output.'
        }
    }
}
