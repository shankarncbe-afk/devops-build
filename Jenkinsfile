pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "shan2711/react-prod"
        CONTAINER_NAME = "react-prod"
    }

    stages {
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $DOCKER_IMAGE:latest ./build'
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                    echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin
                    docker push $DOCKER_IMAGE:latest
                    '''
                }
            }
        }

        stage('Deploy with Monitoring') {
            steps {
                sh '''
                cd build
                docker compose down || true
                docker compose up -d --force-recreate
                docker ps
                '''
            }
        }
    }
}
