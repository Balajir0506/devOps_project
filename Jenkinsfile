pipeline {
    agent any

    environment {
        DOCKERHUB_CREDENTIALS = 'dockerhub-credentials'
        IMAGE_NAME = 'balajir0506/flask-ecommerce'
        KUBECONFIG = '/var/lib/jenkins/.kube/config'
    }

    stages {
        stage('Checkout') {
            steps {
                echo "📥 Checking out source code from GitHub (main branch)..."
                git branch: 'main', url: 'https://github.com/Balajir0506/devOps_project.git'
                sh 'ls -l'
            }
        }
    }
}
