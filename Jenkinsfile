
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Starting the build stage'

                sh 'git fetch origin main'
                sh 'git pull --rebase origin main'

                sleep 5

                sh 'docker build --no-cache -t node-app:${BUILD_ID} .'

                sleep 5
            }
        }

        stage('Test') {
            steps {
                echo 'Testing..'

                sh 'docker images | grep -i node'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying....'
            }
        }
    }
       post {
        success {
            echo 'Pipeline ran successfully'
        }
        failure {
            echo 'Pipeline failed'
           }
      }

}


