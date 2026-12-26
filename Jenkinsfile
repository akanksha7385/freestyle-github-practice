
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code'
            }
        }

        stage('Build') {
            steps {
                echo 'Application build started from webhook 3'
            }
        }

        stage('Test') {
            steps {
                echo 'Application testing started'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Application deployed successfully'
            }
        }

        stage('Credentials Practice') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'github-practice-credentials',
                    usernameVariable: 'MY_USER',
                    passwordVariable: 'MY_PASSWORD'
                )]) {
                    sh '''
                        echo "Username is: $MY_USER"
                        echo "Password is securely stored in Jenkins"
                    '''
                }
            }
        }
    }
}
