pipeline {
    agent any

    stages {
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t tfp-django:${BUILD_NUMBER} tfp-main/TFP'
            }
        }
    }
}
