pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                git 'https://github.com/Tejas091999/Jenkins_website.git'
            }
        }

        stage('Install') {
            steps {
                bat 'npm install'
            }
        }

        stage('Kill Old Server') {
            steps {
                bat '''
                for /f "tokens=5" %a in ('netstat -ano ^| findstr :3000') do taskkill /PID %a /F
                '''
            }
        }

        stage('Run Server') {
            steps {
                bat 'start /B node app.js'
            }
        }

    }
}