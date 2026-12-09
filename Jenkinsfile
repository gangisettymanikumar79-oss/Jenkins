pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                script {
                    Sh  """
                        echo "Building"
                        """
                }
                
            }
        }
        stage('Test') {
            steps {
                 script {
                    Sh  """
                        echo "Testing"
                        """
                }
            }
        }
        stage('Deploy') {
            steps {
                 script {
                    Sh  """
                        echo "Deploying"
                        """
                }
            }
        }
    }
}