pipeline {
    agent any 
    environment {
        EC2_IP = "18.206.139.139"
    }
    stages {
        stage('Git checkout code') {
            steps {
                git branch: 'main', 
                credentialsId: 'mymicro-github', 
                url: 'https://github.com/umapathy1729/Microservice-Project.git'
            }
        }
        stage('Deploy to EC2') {
            steps {
                sshagent(['mymicro-key']) {
                    sh '''
                    ssh -o StrictHostKeyChecking=no ubuntu@${EC2_IP} '
                    set -e
                    rm -rf Microservice-Project
                    git clone git@github.com:umapathy1729/Microservice-Project.git

                    cd Microservice-Project
                    git checkout main
                    git pull origin main

                    docker system prune -f &&
                    docker compose down &&
                    docker compose up -d --build

                    '
                    '''
                }
            }
        }
    }
}
