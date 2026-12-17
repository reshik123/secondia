pipeline {
    agent any

    tools {
        // 'Maven' must match the exact name configured in Jenkins -> Global Tool Configuration
        maven 'Maven'
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                // Pulls the latest code from your GitHub repository
                checkout scm
            }
        }

        stage('2. Build & JUnit Tests') {
            steps {
                // Compiles App.java, runs AppTest.java, and packages the .jar file
                bat 'mvn clean package'
            }
        }

        stage('3. SonarQube Analysis') {
            steps {
                // 'SonarQube-Server' must match the name configured in Jenkins -> System
                withSonarQubeEnv('SonarQube-Server') {
                    bat 'mvn sonar:sonar'
                }
            }
        }

        stage('4. Build Docker Image') {
            steps {
                // Builds the Docker image using your Dockerfile
                bat 'docker build -t shape-area:latest .'
            }
        }

        stage('5. Run Docker Container') {
            steps {
                // Runs the container and prints your Circle and Square outputs to the console
                bat 'docker run --rm shape-area:latest'
            }
        }
    }
}
