pipeline {
    agent any

    tools {
        maven 'Maven-3.10'
        jdk 'JDK 25'
    }

    environment {
        DOCKERHUB_USERNAME = 'yashwanthn26'
        IMAGE_NAME         = "${DOCKERHUB_USERNAME}/second-ia"
        SONAR_PROJECT      = 'second-IA'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/BeAsTDrAgOn/second-IA.git'
            }
        }

        stage('Build & Test') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    bat """
                        mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar ^
                          -Dsonar.projectKey=%SONAR_PROJECT% ^
                          -Dsonar.projectName="%SONAR_PROJECT%" ^
                          -Dsonar.host.url=%SONAR_HOST_URL% ^
                          -Dsonar.token=%SONAR_AUTH_TOKEN%
                    """
                }
            }
        }

        stage('Build & Push Docker Image') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'docker', usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                    bat """
                        echo %DH_PASS%| docker login -u %DH_USER% --password-stdin && ^
                        docker build -t %IMAGE_NAME%:%BUILD_NUMBER% -t %IMAGE_NAME%:latest . && ^
                        docker push %IMAGE_NAME%:%BUILD_NUMBER% && ^
                        docker push %IMAGE_NAME%:latest
                    """
                }
            }
        }
    }

    post {
        always {
            bat 'docker logout || exit /b 0'
        }
    }
}
