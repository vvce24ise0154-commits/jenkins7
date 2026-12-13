Jenkinsfile
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Compiling Java Program'
                bat 'javac AppTest.java'
            }
        }

        stage('Test') {
            steps {
                echo 'Running Java Program'
                bat 'java AppTest'
            }
        }
    }
}
