pipeline {
    agent any
    environment {
        
        DOCKER_IMAGE = "kshitijshri99/question_3"
        DOCKER_CREDENTIALS_ID = 'new_credentials'
    }
    stages {
        stage('Build & Tag Image') {
            steps {
                script {
                    
                    appImage = docker.build("${DOCKER_IMAGE}:${BUILD_NUMBER}")
                }
            }
        }
        stage('Push to DockerHub') {
            steps {
                script {
                  
                    docker.withRegistry('', new_credentials) {
                        appImage.push()
                        appImage.push('latest') // Optional: Also tag as latest
                    }
                }
            }
        }
    }
    post {
        always {
   
            sh "docker rmi ${DOCKER_IMAGE}:${BUILD_NUMBER} ${DOCKER_IMAGE}:latest || true"
        }
    }
}

