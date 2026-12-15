pipeline {
    agent any

    tools {
        // Install the Maven version configured as "M398"
        maven "M3103"
    }

    stages {
        stage('Echo Version') {
            steps {
                sh 'echo Print Maven Version'
                sh 'mvn -version'
            }
        }

        stage('Build') {
            steps {
                // Clone the repository (defaults to branch "master")
                //git branch: 'main', changelog: false, poll: false, url: 'https://github.com/azdn949/jenkins-hello-world.git'
                
                // Build without running tests
                sh 'mvn clean package -DskipTests=true'
            }
        }

        stage('Unit Test') {
            steps {
                script {
                    for (int i = 0; i < 60; i++) {
                      echo "${i + 1}"
                      sleep 1
                    }
                }
                // Execute JUnit tests
                sh 'mvn test'
            }
        }
    }
}
