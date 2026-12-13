
pipeline {
    agent any

    stages {
        stage('Check Java') {
            steps {
                bat 'java -version'
                bat 'javac -version'
            }
        }

        stage('Compile') {
            steps {
                bat 'if not exist out mkdir out'
                bat 'javac -d out AppTest.java'
            }
        }

        stage('Run Java Program') {
            steps {
                bat 'java -cp out AppTest'
            }
        }
    }

    post {
        success {
            echo 'BUILD SUCCESSFUL!'
        }
        failure {
            echo 'BUILD FAILED!'
        }
    }
}
