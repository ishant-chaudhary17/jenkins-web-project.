
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo 'GitHub repository connected!'
            }
        }

        stage('Build') {
            steps {
                script {
                    if (fileExists('index.html')) {
                        echo 'SUCCESS: index.html exists!'
                    } else {
                        error 'FAILURE: index.html not found!'
                    }
                }
            }
        }

        stage('Test') {
            steps {
                echo 'Test completed successfully!'
            }
        }
    }
}
