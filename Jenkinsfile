pipeline {
    agent any

    stages {
        stage('Preparation') {
            steps {
                echo 'Cloning repository (automatically handled by Jenkins)...'
            }
        }

        stage('Build') {
            steps {
                echo 'Building the project...'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploy step (just a demo)...'
            }
        }
    }
}
