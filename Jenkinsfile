pipeline {
    agent { label 'n21-kube' }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Check Kubernetes Cluster') {
            steps {
                sh '''
                    kubectl get nodes
                    kubectl get pods
                    kubectl get svc
                    kubectl get deployments
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                    kubectl apply -f k8s/
                    kubectl get all
                '''
            }
        }
    }

    post {
        success {
            echo 'Deployment completed successfully.'
        }
        failure {
            echo 'Deployment failed.'
        }
    }
}
