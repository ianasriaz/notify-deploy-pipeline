pipeline {
    agent any

    environment {
        IMAGE_NAME = "notify-deploy-pipeline"
        CONTAINER_NAME = "notify-container"
        PORT = "8081"
        BUILD_LOG = "build_log.txt"

        // Gmail credentials must be set in Jenkins -> Manage Credentials
        EMAIL_RECIPIENT = "youraddress@gmail.com"
        GCHAT_WEBHOOK = "https://chat.googleapis.com/v1/spaces/XXXX/messages?key=XXXX&token=XXXX"
    }

    stages {
        stage('Cleanup Old Containers') {
            steps {
                script {
                    sh '''
                    docker stop $CONTAINER_NAME || true
                    docker rm $CONTAINER_NAME || true
                    docker rmi $IMAGE_NAME || true
                    '''
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    sh 'docker build -t $IMAGE_NAME .'
                }
            }
        }

        stage('Run Docker Container') {
            steps {
                script {
                    sh 'docker run -d -p $PORT:80 --name $CONTAINER_NAME $IMAGE_NAME'
                }
            }
        }

        stage('Log Build Status') {
            steps {
                script {
                    def status = "Build successful on ${new Date()}"
                    writeFile file: BUILD_LOG, text: status
                    sh "cat ${BUILD_LOG}"
                }
            }
        }

        stage('Send Gmail Notification') {
            steps {
                mail bcc: '',
                     body: 'The Jenkins pipeline build and deployment were successful!',
                     from: 'jenkins@example.com',
                     subject: 'Build Success: Notify Deploy Pipeline',
                     to: EMAIL_RECIPIENT
            }
        }

        stage('Notify Google Chat') {
            steps {
                script {
                    def message = '{"text": "🚀 Jenkins build succeeded for notify-deploy-pipeline!"}'
                    sh """curl -X POST -H 'Content-Type: application/json' \
                    -d '${message}' $GCHAT_WEBHOOK"""
                }
            }
        }
    }

    post {
        failure {
            mail to: "${EMAIL_RECIPIENT}",
                 subject: "❌ Jenkins Build Failed",
                 body: "The pipeline failed. Check Jenkins logs for details."
        }
    }
}
