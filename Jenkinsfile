pipeline {
    agent any

    stages {
        stage('Build and Test') {
            steps {
                sh 'chmod +x mvnw'
                sh './mvnw clean verify'
            }
        }
    }

    post {
        success {
            echo 'BookMyShow build and tests passed!'
        }
        failure {
            echo 'BookMyShow pipeline failed. Check the console output.'
        }
    }
}
