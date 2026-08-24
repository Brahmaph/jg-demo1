pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                bat 'if not exist build mkdir build'
                bat 'javac -d build src\\Main.java'
            }
        }

        stage('Run') {
            steps {
                bat 'java -cp build Main'
            }
        }
    }

    post {
        success {
            echo 'Java project built successfully!'
        }

        failure {
            echo 'Build failed!'
        }
    }
}