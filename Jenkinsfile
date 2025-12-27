pipeline {
    agent any

    parameters {
        choice(
            name: 'DEPLOY_ENV',
            choices: ['DEV', 'PROD'],
            description: 'Choose environment'
        )
    }

    stages {

        stage('Prepare') {
            steps {
                echo "Selected Environment: ${params.DEPLOY_ENV}"
            }
        }

        stage('Deploy to DEV') {
            when {
                expression { params.DEPLOY_ENV == 'DEV' }
            }
            steps {
                bat 'dev.bat'
            }
        }

        stage('Deploy to PROD') {
            when {
                expression { params.DEPLOY_ENV == 'PROD' }
            }
            steps {
                bat 'prod.bat'
            }
        }
    }

    post {
        always {
            echo 'Pipeline finished'
        }
    }
}
