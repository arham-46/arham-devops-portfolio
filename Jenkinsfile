
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Deploy to S3') {
            steps {
                sh '''
                    aws s3 sync . s3://arham-devops-bucket/ \
                    --exclude ".git/*" \
                    --exclude "Jenkinsfile" \
                    --region ap-southeast-2
                '''
            }
        }
    }

    post {
        success {
            echo 'Website deployed successfully to S3!'
        }
        failure {
            echo 'Website deployment failed!'
        }
    }
}

