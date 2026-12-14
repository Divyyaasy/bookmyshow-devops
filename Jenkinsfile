pipeline {
    agent any

    stages {
        stage('Build and Test') {
            steps {
                sh 'chmod +x mvnw'
                sh './mvnw clean verify'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                   sh './mvnw org.sonarsource.scanner.maven:sonar-maven-plugin:3.11.0.3922:sonar -Dsonar.projectKey=BookMyShow-Backend'
                                  }
            }
        }
    }

    post {
        success {
            echo 'Build, tests and SonarQube analysis completed!'
        }
        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}
