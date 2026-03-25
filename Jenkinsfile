pipeline {
    agent any

    stages {


        stage('Install Dependencies') {
            steps {
                sh 'mvn clean install'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                docker build -t my-k8s-app:v1 .
                docker tag my-k8s-app:v1 rakeshthagilla/my-k8s-app:v1
                '''
            }
        }

        stage('Push Docker Image') {
            steps {
                sh 'docker push rakeshthagilla/my-k8s-app:v1'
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
                kubectl apply -f deployment.yaml

                kubectl apply -f deployment.yaml

                minikube service my-app
                '''
            }
        }
    }
}
