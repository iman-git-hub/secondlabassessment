
pipeline {
    agent any

    tools {
        jdk 'JDK 25'
        maven 'Maven-3.10'
    }

    stages {

        stage('Git Checkout') {
            steps {
                echo 'Checking out GitHub repository'
                git branch: 'main',
                    url: 'https://github.com/iman-git-hub/secondlabassessment.git'
            }
        }

        stage('Compile') {
            steps {
                echo 'Compiling Java program'
                bat 'mvn clean compile'
            }
        }

        stage('Unit Testing') {
            steps {
                echo 'Running JUnit test cases'
                bat 'mvn test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Build') {
            steps {
                echo 'Building Maven project'
                bat 'mvn package'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo 'Analyzing code using SonarQube'
                withSonarQubeEnv('SonarQube Server') {
                    bat 'mvn sonar:sonar -Dsonar.projectKey=secondlabassessment'
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }
    }

    post {
        success {
            echo 'CI Pipeline executed successfully!'
        }

        failure {
            echo 'CI Pipeline failed! Check Console Output.'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}
