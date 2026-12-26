
pipeline {
    agent any
 parameters {
        choice(
            name: 'ENVIRONMENT',
            choices: ['dev', 'qa', 'prod'],
            description: 'Select deployment environment'
        )
    }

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
        stage('Deploy') {
            steps {
                echo 'Application deployed successfully'
            }
        }

        stage('Environment Selection') {
            steps {
                echo "Selected Environment: ${params.ENVIRONMENT}"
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
           stage('Environment Variables') {
    steps {
        sh '''
            echo "Job Name: $JOB_NAME"
            echo "Build Number: $BUILD_NUMBER"
            echo "Build URL: $BUILD_URL"
            echo "Workspace: $WORKSPACE"
        '''
    }
} 
        }
    }

