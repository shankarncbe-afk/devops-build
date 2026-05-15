pipeline {
    agent any

    environment {
        DEV_IMAGE = "shan2711/react-dev"
        PROD_IMAGE = "shan2711/react-prod"
    }

    stages {

        stage('Clone') {
            steps {
                git branch: 'dev',
                url: 'https://github.com/shankarncbe-afk/devops-build.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t react-app .'
            }
        }

        stage('Push Dev Image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {

                    sh '''
                    echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin

                    docker tag react-app $DEV_IMAGE:$BUILD_NUMBER

                    docker push $DEV_IMAGE:$BUILD_NUMBER
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                docker stop react-container || true
                docker rm react-container || true

                docker run -d \
                  --name react-container \
                  -p 80:80 \
                  $DEV_IMAGE:$BUILD_NUMBER
                '''
            }
        }
    }
}
