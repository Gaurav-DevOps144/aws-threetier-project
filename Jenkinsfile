pipeline {
    agent any
    stages {
        stage('Clone') {
            steps {
                echo 'Repository cloned successfully!'
            }
        }
        stage('Build Docker') {
            steps {
                sh 'docker compose -f docker/compose.yml build'
            }
        }
    }
}
