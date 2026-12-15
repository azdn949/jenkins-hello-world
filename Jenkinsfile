pipeline {
    agent any

    tools {
        // Install the Maven version configured as "M398"
        maven "M3"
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
                archiveArtifacts 'target/hello-demo-*.jar'
            }
        }

        stage('Unit Test') {
            steps {
                // Execute JUnit tests
                sh 'mvn test'
                junit testResults: 'target/surefire-reports/TEST-*.xml', keepProperties: true, keepTestNames: true
            }
        }
    }
}
