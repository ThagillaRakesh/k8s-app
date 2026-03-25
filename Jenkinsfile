pipeline {
    agent any

    stages {

        stage('Install Dependencies') {
            steps {
                sh 'mvn clean package -Dmaven.test.skip=true'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                docker build -t my-k8s-app:${BUILD_NUMBER} .
                docker tag my-k8s-app:${BUILD_NUMBER} rakeshthagilla/my-k8s-app:latest
                '''
            }
        }

        stage('Push Docker Image') {
            steps {
                sh 'docker push rakeshthagilla/my-k8s-app:latest'
            }
        }

        stage('Start Minikube if not running') {
            steps {
                sh '''
                if ! minikube status | grep -q "apiserver: Running"; then
                    echo "Minikube is not running. Starting now..."
                    minikube start --driver=docker --memory=2048 --cpus=2
                fi
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                # Load latest image into Minikube
                minikube image load rakeshthagilla/my-k8s-app:v1

                # Apply manifests
                minikube kubectl -- apply -f deployment.yaml
                minikube kubectl -- apply -f service.yaml
                minikube service my-app
                '''
            }
        }
    }
}
