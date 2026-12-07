pipeline {
    agent any

    environment {
        APP_NAME = 'jenkins-cicd-demo'
    }

    stages {
        stage('Initialize') {
            steps {
                echo "Initializing ${APP_NAME}"
                sh 'echo "Workspace ready"'
            }
        }

        stage('Build') {
            steps {
                echo 'Building the project'
                sh 'echo "Build Successful"'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests'
                sh 'test -f index.html'
                sh 'echo "Test Passed"'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying the application (demo)'
                sh 'mkdir -p deploy'
                sh 'cp index.html deploy/index.html'
                sh 'echo "Deployment Successful"'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline Successful!'
        }
        failure {
            echo 'CI/CD Pipeline Failed!'
        }
        always {
            echo 'Pipeline execution finished.'
        }
    }
}
