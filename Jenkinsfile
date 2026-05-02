pipeline {
    agent any

    triggers {
        pollSCM('* * * * *')
    }

    stages {

        stage('Build') {
            steps {
                echo 'Stage 1 - Build'
                echo 'Tool: Maven'
                echo 'Task: Compiling and packaging the application'
            }
        }

        stage('Unit and Integration Tests') {
            steps {
                echo 'Stage 2 - Unit and Integration Tests'
                echo 'Tools: JUnit (unit tests), Selenium (integration tests)'
                echo 'Task: Running tests to ensure code works as expected'
            }
        }

        stage('Code Analysis') {
            steps {
                echo 'Stage 3 - Code Analysis'
                echo 'Tool: SonarQube'
                echo 'Task: Analysing code quality and ensuring industry standards'
            }
        }

        stage('Security Scan') {
            steps {
                echo 'Stage 4 - Security Scan'
                echo 'Tool: OWASP Dependency-Check'
                echo 'Task: Scanning for vulnerabilities in the code'
            }
        }

        stage('Deploy to Staging') {
            steps {
                echo 'Stage 5 - Deploy to Staging'
                echo 'Tool: AWS CLI'
                echo 'Task: Deploying application to AWS EC2 staging server'
            }
        }

        stage('Integration Tests on Staging') {
            steps {
                echo 'Stage 6 - Integration Tests on Staging'
                echo 'Tool: Selenium'
                echo 'Task: Testing the application in the staging environment'
            }
        }

        stage('Deploy to Production') {
            steps {
                echo 'Stage 7 - Deploy to Production'
                echo 'Tool: AWS CLI'
                echo 'Task: Deploying application to AWS EC2 production server'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed.'
        }
    }
}