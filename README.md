pipeline {
    agent any
    stages {
        stage('Clone Repo') {
            steps {
                git 'https://github.com/your-username/amazon-automation.git'
            }
        }
        stage('Start Grid') {
            steps {
                sh 'docker-compose up -d'
            }
        }
        stage('Run Tests') {
            steps {
                sh 'mvn test'
            }
        }
        stage('Results') {
            steps {
                echo 'Test execution completed'
            }
        }
    }
    post {
        always {
            sh 'docker-compose down'
        }
    }
}
