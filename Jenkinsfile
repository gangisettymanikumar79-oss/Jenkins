pipeline {
    agent {
        node {
            label 'ROBOSHOP'
        }
    }
     environment { 
        COURSE = 'jenkins'
    }
    /* environment { 
        PROJECT = 'nginx'
        
    } */
    options {
        disableConcurrentBuilds()
        timeout(time: 1, unit: 'SECONDS') 
    }
    stages {
        stage('Build') {
            steps {
                script {
                    sh """
                        echo "Building"
                        echo "COURSE is :${COURSE}"
                        sleep 5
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


    post { 
            always { 
                echo 'I will always say Hello again!'
            }
            success { 
                echo 'I will run when success'
            }
            failure { 
                echo 'I will Run when it is failed'
            }
        }  
}  

