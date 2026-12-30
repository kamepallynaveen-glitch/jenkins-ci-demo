
pipeline {

    agent any

    tools {
        maven 'Maven-3'
    }

    stages {

        stage('Checkout') {

            steps {
                echo 'Downloading source code from GitHub'

                git branch: 'main',
                    url: 'https://github.com/kamepallynaveen-glitch/jenkins-ci-demo.git'
            }
        }

        stage('Build') {

            steps {
                echo 'Compiling Java application'

                sh 'mvn clean compile'
            }
        }

        stage('Testing') {

            steps {
                echo 'Executing JUnit test cases'

                sh 'mvn test'
            }

            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Package') {

            steps {
                echo 'Packaging Java application'

                sh 'mvn package -DskipTests'
            }
        }

        stage('Archive Artifacts') {

            steps {
                echo 'Archiving JAR files'

                archiveArtifacts artifacts: 'target/*.jar',
                    fingerprint: true
            }
        }
    }

    post {

        success {
            echo 'CI Pipeline Completed Successfully!'
        }

        failure {
            echo 'CI Pipeline Failed! Check Console Output.'
        }

        always {
            echo 'Jenkins Pipeline Execution Completed.'
        }
    }
}
