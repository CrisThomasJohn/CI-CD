
pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                url: 'https://github.com/CrisThomasJohn/CI-CD.git'
            }
        }

        stage('Build') {
            steps {
                sh 'docker build -t mywebsite:v1 .'
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker rm -f mywebsite || true'
                sh 'docker run -d -p 80:80 --name mywebsite mywebsite:v1'
            }
        }

        stage('Verify') {
            steps {
                sh 'curl -f http://localhost/'
            }
        }
    }
}
