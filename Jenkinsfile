pipeline {
    agent any

    tools {
        maven 'Maven-3.10'
    }

    environment {
        DOCKER_IMAGE = "reshik2006/shape-area"
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Build & JUnit Tests') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('3. SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube-Server') {
                    bat 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar'
                }
            }
        }

        stage('4. Build Docker Image') {
            steps {
                bat "docker build -t ${DOCKER_IMAGE}:latest ."
            }
        }

        stage('5. Push to Docker Hub') {
            steps {
                bat 'docker login -u reshik2006 -p dckr_pat_rH6lBMtUGusBv1ZUs9Jm4JWhACE'
                bat "docker push ${DOCKER_IMAGE}:latest"
                bat 'docker logout'
            }
        }
    }
}
