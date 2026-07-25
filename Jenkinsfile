pipeline {
    agent any

    stages {

        stage('Preparation') {
            steps {
                echo 'Preparing the workspace...'
            }
        }

        stage('Verification') {
            steps {
                echo 'Running basic verification...'
            }
        }

    }

    post {

        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline execution failed.'
        }

        always {
            echo 'Cleaning up after execution.'
        }
    }
}
