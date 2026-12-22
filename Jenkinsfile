
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Fetching source code'
            }
        }

        stage('Execute PyTest') {
            steps {
                bat '"C:\\Program Files\\Python314\\python.exe" -m pytest -v --junitxml=pytest-results.xml'
            }
        }

        stage('Publish Test Results') {
            steps {
                junit 'pytest-results.xml'
            }
        }
    }
}
