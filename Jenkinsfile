
pipeline {
    agent any

    stages {

        stage('Checkout Git') {
            steps {
                echo 'Pulling code from Git develop branch'
                checkout scm
            }
        }

        stage('Create Destination Folder') {
            steps {
                bat '''
                if not exist C:\\Jenkins\\develop-copy (
                    mkdir C:\\Jenkins\\develop-copy
                )
                '''
            }
        }

        stage('Copy Git Files') {
            steps {
                bat '''
                robocopy "%WORKSPACE%" "C:\\Jenkins\\develop-copy" /E /XD .git
                if %ERRORLEVEL% LEQ 7 exit /b 0
                exit /b %ERRORLEVEL%
                '''
            }
        }

        stage('Verify Files') {
            steps {
                bat '''
                dir C:\\Jenkins\\develop-copy
                '''
            }
        }
    }

    post {
        success {
            echo 'Git files successfully copied!'
        }

        failure {
            echo 'Pipeline execution failed!'
        }
    }
}
