pipeline {
    agent any

    stages {
        stage('Pull Flink Image') {
            steps {
                sh 'docker pull flink:latest'
            }
        }

        stage('Run Flink') {
            steps {
                sh '''
                docker stop flink || true
                docker rm flink || true
                docker run -d -p 8081:8081 --name flink flink:latest
                '''
            }
        }
    }
}