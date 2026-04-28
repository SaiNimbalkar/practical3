pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo "Building Docker Image..."
                
                bat 'docker build -t flask-deploy-app .'
            }
        }

        stage('Test') {
            steps {
                echo "Running Tests inside Docker..."
                bat 'docker run --rm flask-deploy-app pytest'
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying Container..."

                bat 'docker stop flask-container || exit 0'
                bat 'docker rm flask-container || exit 0'

                bat 'docker run -d -p 5000:5000 --name flask-container flask-deploy-app'
            }
        }
    }
}