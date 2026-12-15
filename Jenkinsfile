
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code from GitHub'
                git branch: 'main',
                    url: 'https://github.com/akhilJayaraj14/jenkins-cicd-demo.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building the application'
            }
        }

        stage('Test') {
            steps {
                sh 'test -f index.html'
                echo 'Application test passed'
            }
        }

        stage('Deploy') {
            steps {
                sh 'cp index.html /usr/share/nginx/html/index.html'
                echo 'Application deployed successfully'
            }
        }
    }
}
