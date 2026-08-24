pipeline {
    agent any

    stages {

        stage('Build Java') {
            steps {
                bat 'if not exist build mkdir build'
                bat 'javac -d build src\\Main.java'
            }
        }

        stage('Test Java') {
            steps {
                bat 'java -cp build Main'
            }
        }

        stage('Prepare Website') {
            steps {
                bat 'if exist website rmdir /s /q website'
                bat 'mkdir website'
                bat 'xcopy frontend website /E /I /Y'
            }
        }

        stage('Archive Website') {
            steps {
                archiveArtifacts artifacts: 'website\\**',
                                 fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'Java build and frontend preparation completed!'
        }

        failure {
            echo 'Build failed!'
        }
    }
}