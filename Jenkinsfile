
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "lakshya213125/jenkins-docker-demo"
        CREDENTIALS_ID = "lakshya213125"
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Getting source code from GitHub'
                checkout scm
            }
        }

        stage('Build Java Application') {
            steps {
                echo 'Building Java application using Maven'
                bat '"C:\\Users\\Student-A\\apache-maven-3.9.6\\bin\\mvn.cmd" clean package'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image'
                bat 'docker build -t %DOCKER_IMAGE%:build-%BUILD_NUMBER% .'
                bat 'docker tag %DOCKER_IMAGE%:build-%BUILD_NUMBER% %DOCKER_IMAGE%:latest'
            }
        }

        stage('Login to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: "${CREDENTIALS_ID}",
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    bat 'docker login -u "%DOCKER_USER%" --password-stdin'
                }
            }
        }

        stage('Push Docker Images') {
            steps {
                bat 'docker push %DOCKER_IMAGE%:build-%BUILD_NUMBER%'
                bat 'docker push %DOCKER_IMAGE%:latest'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}
