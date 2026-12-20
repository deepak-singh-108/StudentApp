
pipeline {

    agent any

    stages {

        stage('Welcome') {
            steps {
                echo 'Welcome to StudentApp Jenkins Pipeline!'
            }
        }

        stage('Check Java') {
            steps {
                bat 'java -version'
            }
        }

        stage('Check Maven') {
            steps {
                bat 'mvn -version'
            }
        }

        stage('Build Application') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('Verify JAR') {
            steps {
                bat 'dir target\\*.jar'
            }
        }

        // New stage: Archive generated JAR
        stage('Archive JAR') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar',
                                 fingerprint: true
            }
        }

    }

    post {
        success {
            echo 'StudentApp build completed successfully!'
        }

        failure {
            echo 'StudentApp build failed!'
        }
    }
}
