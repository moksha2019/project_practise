pipeline {
    agent {
        label 'k8-slave'
    }
    tools {
        maven 'maven-3.8.8'
        jdk 'jdk-17'
    }
    environment {
        APPLICATION_NAME = "Eureka"
    }
    stages {
        stage ('Build'){
            steps {
                echo "Building the application: ${env.APPLICATION_NAME}"
            }
        }
    }
}
