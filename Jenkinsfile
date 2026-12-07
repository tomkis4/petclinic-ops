
pipeline {
    agent any

    tools {
        jdk 'Java'
    }

    environment {
        JAVA_HOME = tool 'Java'
        PATH = "${JAVA_HOME}\\bin;${env.PATH}"
    }

    stages {

        stage('Initialize') {
            steps {
                echo 'Initializing Petclinic pipeline...'
                bat 'java -version'
            }
        }

        stage('Checkout') {
            steps {
                echo 'Pobieranie repozytorium Petclinic...'
                git branch: 'main',
                    url: 'https://github.com/spring-projects/spring-petclinic.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Budowanie projektu Petclinic...'
                bat '.\\mvnw.cmd clean package'
            }
        }

        stage('Test') {
            steps {
                echo 'Uruchamianie testów Petclinic...'
                bat '.\\mvnw.cmd test'
            }

            post {
                always {
                    echo 'Publikowanie raportów JUnit...'
                    junit 'target\\surefire-reports\\*.xml'
                }
            }
        }

        stage('Run') {
            steps {
                echo 'Uruchamianie aplikacji Petclinic na porcie 8090...'

                bat '''for %%f in (target\\*.jar) do "%JAVA_HOME%\\bin\\java" -Dserver.port=8090 -jar "%%f"'''
            }
        }
    }

    post {
        success {
            echo 'BUILD SUCCESS - Pipeline zakończony poprawnie!'
        }

        failure {
            echo 'BUILD FAILURE - Wystąpił błąd!'
        }
    }
}
