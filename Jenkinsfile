pipeline {
    agent any 

    tools {
        // Tells Jenkins to use a pre-configured Maven installation named 'maven-3'
        maven 'maven-3' 
    }

    stages {
        stage('Checkout') {
            steps {
                // Pulls the latest code changes from your Git repository
                checkout scm
            }
        }

        stage('Compile & Test') {
            steps {
                // Compiles the Java source code and runs unit tests
                sh 'mvn clean test'
            }
        }

        stage('Package App') {
            steps {
                // Builds the executable .jar file inside the target folder
                sh 'mvn package -DskipTests'
            }
        }
    }
}