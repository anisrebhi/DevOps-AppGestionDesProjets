pipeline {
    agent any
    environment {
        DOCKERHUB      = credentials('dockerhub-creds')
        IMAGE_BACKEND  = "anisrebhi0/projets-backend"
        IMAGE_FRONTEND = "anisrebhi0/projets-frontend"
    }
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Build Images') {
            steps {
                sh 'docker build -t $IMAGE_BACKEND:$BUILD_NUMBER -t $IMAGE_BACKEND:latest ./backend'
                sh 'docker build -t $IMAGE_FRONTEND:$BUILD_NUMBER -t $IMAGE_FRONTEND:latest ./frontend'
            }
        }
        stage('Push Images') {
            steps {
                sh 'echo $DOCKERHUB_PSW | docker login -u $DOCKERHUB_USR --password-stdin'
                sh 'docker push $IMAGE_BACKEND:$BUILD_NUMBER'
                sh 'docker push $IMAGE_BACKEND:latest'
                sh 'docker push $IMAGE_FRONTEND:$BUILD_NUMBER'
                sh 'docker push $IMAGE_FRONTEND:latest'
            }
        }
        stage('Deploy') {
            steps {
                sh 'docker compose -p devops-appgestiondesprojets up -d --build'
            }
        }
    }
    post {
        always { sh 'docker logout || true' }
    }
}
