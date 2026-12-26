pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Source code checkout successful!'
            }
        }

        stage('Verify Files') {
            steps {
                sh '''
                    test -f index.html
                    test -f Dockerfile
                    echo "Required files verified."
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t securewebapp:v2 .'
            }
        }

        stage('Test Docker Image') {
            steps {
                sh 'docker image inspect securewebapp:v2'
                echo 'Docker image created successfully!'
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                    docker rm -f securewebapp-deploy || true
                    docker run -d --name securewebapp-deploy -p 8084:80 securewebapp:v2
                '''
            }
        }
    }
}