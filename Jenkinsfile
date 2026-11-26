pipeline {
    agent any

    environment {
        APP_NAME = 'flask-vuln-app'
        SONAR_HOST = 'http://sonarqube:9000'
        SONAR_TOKEN = credentials('sonar-token')
    }

    stages {
        stage('Build') {
            steps {
                sh 'docker build -t ${APP_NAME}:latest .'
            }
        }

        stage('Test') {
            steps {
                sh 'docker run --rm -v "${WORKSPACE}:/app" ${APP_NAME}:latest python -m unittest test_app.py'
            }
        }

        stage('Analyze') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh '''
                        docker run --rm --network devsecops-net \
                          -v "${WORKSPACE}:/usr/src" \
                          sonarsource/sonar-scanner-cli \
                          -Dsonar.projectKey=flask-vuln-app \
                          -Dsonar.sources=. \
                          -Dsonar.host.url=${SONAR_HOST} \
                          -Dsonar.login=${SONAR_TOKEN}
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f ${APP_NAME} || true
                    docker run -d --name ${APP_NAME} --network devsecops-net -p 5000:5000 ${APP_NAME}:latest
                    sleep 3
                '''
            }
        }

        stage('Security Test') {
            steps {
                dependencyCheck additionalArguments: '--scan . --format ALL', odcInstallation: 'Dependency-Check'
                dependencyCheckPublisher pattern: 'dependency-check-report.xml'
                sh '''
                    mkdir -p zap-report
                    chmod 777 zap-report
                    docker run --rm --network devsecops-net \
                      -v "${WORKSPACE}/zap-report:/zap/wrk:rw" \
                      ghcr.io/zaproxy/zaproxy:stable zap-baseline.py \
                      -t http://flask-vuln-app:5000/hello?name=TEST \
                      -r zap_report.html || true
                '''
                archiveArtifacts artifacts: 'zap-report/zap_report.html, dependency-check-report.*', allowEmptyArchive: true
            }
        }
    }
}
