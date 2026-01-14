pipeline {
    agent any

    tools {
        nodejs 'NodeJS 18.0.0'
    }

    stages {

        stage('Clone Code') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/hishamhaskar/NSDC_Devops.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                dir('welcome-react') {      // 👈 React app folder
                    bat 'npm install'
                }
            }
        }

        stage('Build React App') {
            steps {
                dir('welcome-react') {      // 👈 React app folder
                    bat 'npm run build'
                }
            }
        }
    }

    post {
        success {
            echo 'React build successful 🎉'
        }
        failure {
            echo 'Build failed ❌'
        }
    }
}
