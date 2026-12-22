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

        stage('Deploy') {
            steps {
                sh 'docker compose -f docker/compose.yml down || true'
                sh 'docker compose -f docker/compose.yml up -d'
            }
        }

        stage('Verify') {
            steps {
                sh 'docker compose -f docker/compose.yml ps'
            }
        }
    }
}
