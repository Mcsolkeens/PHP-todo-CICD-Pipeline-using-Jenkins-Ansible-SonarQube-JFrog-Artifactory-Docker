
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    stages {
        stage('Clean Workspace') {
            steps {
                deleteDir()
                echo 'Jenkins workspace cleaned.'
            }
        }

        stage('Checkout Source') {
            steps {
                checkout scm
                sh '''
                    echo "Current branch:"
                    git branch --show-current
                    echo "Latest commit:"
                    git log -1 --oneline
                '''
            }
        }

        stage('Build and Test') {
            steps {
                sh '''
                    echo "Starting Ant build..."
                    ant -noinput build
                '''
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'

                    withSonarQubeEnv('sonarqube-server') {
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                            -Dproject.settings=sonar.properties
                        """
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }
    }

    post {
        always {
            junit(
                testResults: 'build/logs/junit.xml',
                allowEmptyResults: true
            )

            archiveArtifacts(
                artifacts: 'build/logs/**',
                allowEmptyArchive: true
            )
        }

        success {
            echo 'PHP Todo build, tests, SonarQube analysis and Quality Gate completed successfully.'
        }

        failure {
            echo 'PHP Todo pipeline failed. Check the failed stage and console output.'
        }
    }
}
