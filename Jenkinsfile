pipeline {

    agent any

    environment {
        IMAGE_NAME = "my-node-app"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Build') {
            steps {
                echo "Application Build Complete"
            }
        }

        stage('Test') {
            steps {
                echo "Running Tests..."
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t $IMAGE_NAME .'
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying..."
            }
        }

    }

    post {

        success {
            echo "Pipeline Successful"
        }

        failure {
            echo "Pipeline Failed"
        }

        always {
            echo "Cleaning Workspace"
        }

    }

}