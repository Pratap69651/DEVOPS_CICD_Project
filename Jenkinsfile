pipeline {
    agent any

    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Validate') {
            steps {
                sh '''
                    test -f Dockerfile
                    test -f app/index.html
                    echo "Application files verified"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t pratap-webapp:${BUILD_NUMBER} .
                '''
            }
        }

        stage('Test Application') {
            steps {
                sh '''
                    docker rm -f ci-test-${BUILD_NUMBER} 2>/dev/null || true

                    docker run -d \
                      --name ci-test-${BUILD_NUMBER} \
                      -p 8082:80 \
                      pratap-webapp:${BUILD_NUMBER}

                    sleep 5
                    curl -f http://localhost:8082

                    docker rm -f ci-test-${BUILD_NUMBER}
                '''
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                    docker rm -f webapp 2>/dev/null || true

                    docker run -d \
                      --name webapp \
                      -p 80:80 \
                      pratap-webapp:${BUILD_NUMBER}

                    sleep 5
                    curl -f http://localhost
                '''
            }
        }
    }
}
