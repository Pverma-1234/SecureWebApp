pipeline{
    agent any

    stages{
        stage('Checkout'){
            steps{
                echo "Source code checkout successful!"
            }
        }

        stage('Verify File'){
            steps{
                sh '''
                    test -f index.html
                    test -f Dockerfile
                    echo "All required files are present"
                    '''

            }
        }
        stage('Build Information'){
            steps{
                echo 'SecureWebApp pipeline is running successfully!'
            }
        }
    }
}