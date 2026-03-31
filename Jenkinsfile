pipeline {
    agent any

    triggers {
        cron('H/5 * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking files from workspace'
                bat 'dir'
            }
        }

        stage('Build') {
            steps {
                echo 'Running build step'
                bat 'echo Build started...'
                bat 'echo Jenkins build success > build-log.txt'
            }
        }

        stage('Test') {
            steps {
                echo 'Running test step'
                bat 'type build-log.txt'
                bat 'echo Test passed'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Running deploy step'
                bat 'echo Deploy complete'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully'
        }
        failure {
            echo 'Pipeline failed'
        }
    }
}
