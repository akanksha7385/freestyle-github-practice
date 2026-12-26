

```groovy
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
                echo 'Application build started'
            }
        }

        stage('Test') {
            steps {
                echo 'Application testing started'
            }
        }

        stage('Credentials Practice') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'akanksha01',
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

        // NEW STAGE 1: Create artifact
        stage('Create Artifact') {
            steps {
                sh 'echo "Jenkins Artifact Practice" > build-info.txt'
                echo 'Artifact file created successfully'
            }
        }

        // NEW STAGE 2: Archive artifact
        stage('Archive Artifact') {
            steps {
                archiveArtifacts artifacts: 'build-info.txt', fingerprint: true
            }
        }

        stage('Deploy to DEV') {
            when {
                expression {
                    params.ENVIRONMENT == 'dev'
                }
            }
            steps {
                echo 'Deploying application to DEV environment'
            }
        }

        stage('Deploy to QA') {
            when {
                expression {
                    params.ENVIRONMENT == 'qa'
                }
            }
            steps {
                echo 'Deploying application to QA environment'
            }
        }

        stage('Deploy to PROD') {
            when {
                expression {
                    params.ENVIRONMENT == 'prod'
                }
            }
            steps {
                echo 'Deploying application to PROD environment'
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

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
```
