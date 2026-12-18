
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out GitHub repository'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t my-python-app .'
            }
        }

        stage('Verify Docker Image') {
            steps {
                bat 'docker images my-python-app'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}
