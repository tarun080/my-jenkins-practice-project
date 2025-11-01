// This is a Jenkinsfile
pipeline {
    agent any 

    tools {
        maven 'Maven-3.9' // Use the name from your Global Tool Config
    }

    stages {
        stage('Build') {
            steps {
                // Use bat for Windows
                bat 'mvn clean package'
            }
        }

        stage('Test') {
            steps {
                bat 'mvn test'
            }
        }
    }

    post {
        success {
            echo 'Pipeline succeeded! Archiving artifacts...'
            archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
        }
    }
}