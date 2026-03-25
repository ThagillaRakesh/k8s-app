pipeline {
    agent any

    environment {
        IMAGE_NAME = "rakeshthagilla/my-k8s-app:v1"
    }

    stages {

        stage('Build JAR') {
            steps {
                sh 'mvn clean package -Dmaven.test.skip=true'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                docker build -t my-k8s-app:v1 .
                docker tag my-k8s-app:v1 "rakeshthagilla/my-k8s-app:v1"
                '''
            }
        }

        stage('Push Docker Image') {
            steps {
                sh '''
                docker push "rakeshthagilla/my-k8s-app:v1"
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                echo "Deploying to Kubernetes..."

                kubectl apply -f deployment.yaml
                kubectl apply -f service.yaml

                kubectl rollout status deployment/my-app
                kubectl get pods
                kubectl get svc
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline executed successfully 🚀'
        }
        failure {
            echo 'Pipeline failed ❌'
        }
    }
}
