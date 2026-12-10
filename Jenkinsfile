pipeline {
    agent {
        node {
            label 'ROBOSHOP'
        }
    }
     environment { 
        COURSE = 'jenkins'
    }

    stages {
        stage('Build') {
            steps {
                script {
                    sh """
                        echo "Building"
                        echo "COURSE is:${COURSE}"
                    """
                }
            }
        }
        stage('Test') {
            steps {
                script {
                    sh """
                        echo "Testing"
                    """
                }
            }
        }
        stage('Deploy') {
            steps {
                script {
                    sh """
                        echo "Deploying"
                    """
                }
            }
        }
    }
}