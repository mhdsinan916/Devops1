pipeline {
    agent any

    stages {
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t tfp-django:${BUILD_NUMBER} tfp-main/TFP'
            }
        }

        stage('Deploy Django App') {
            steps {
                sh 'docker rm -f tfp-jenkins-app || true'
                sh 'docker run -d --name tfp-jenkins-app -p 8001:8000 tfp-django:${BUILD_NUMBER}'
            }
        }
    }
}
