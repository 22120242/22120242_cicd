pipeline {
    agent any

    environment {
        IMAGE_NAME = '22120242/my-web-app' 
        
        // ID
        DOCKER_CREDS = credentials('dockerhub-id')
        
        CONTAINER_NAME = 'web-app-22120242'
    }

    stages {
        stage('Build Image') {
            steps {
                script {
                    echo '--- Building Docker Image ---'
                    sh 'docker build -t $IMAGE_NAME:latest .'
                }
            }
        }

        stage('Push to DockerHub') {
            steps {
                script {
                    echo '--- Pushing to DockerHub ---'
                    sh 'echo $DOCKER_CREDS_PSW | docker login -u $DOCKER_CREDS_USR --password-stdin'
                    
                    sh 'docker push $IMAGE_NAME:latest'
                }
            }
        }

        stage('Deploy (Update Project)') {
            steps {
                script {
                    echo '--- Updating Project ---'

                    sh "docker stop $CONTAINER_NAME || true"
                    sh "docker rm $CONTAINER_NAME || true"
                    
                    sh "docker run -d -p 5000:5000 --name $CONTAINER_NAME $IMAGE_NAME:latest"
                }
            }
        }
    }
}
