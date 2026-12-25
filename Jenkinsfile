pipeline {
    agent any

    stages {
        stage('Hello World') {
            steps {
                echo 'Hello from Jenkins!'
                sh 'cat index.js'
            }
        }

        stage('Build') {
            steps {
                echo 'Build stage started'
                echo 'Build completed successfully'
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution completed'
        }
        success {
            echo 'Pipeline successful!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}
