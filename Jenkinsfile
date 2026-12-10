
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

                sh 'echo "Current branch:"'
                sh 'git branch --show-current'
                sh 'echo "Latest commit:"'
                sh 'git log -1 --oneline'
            }
        }

        stage('Build and Test') {
            steps {
                sh 'echo "Starting Ant build..."'
                sh 'ant -noinput build'
            }
        }

        stage('PHPLoc Metrics') {
            steps {
                plot(
                    csvFileName: 'plot-a70bbb27-d7ec-45ff-b838-5e416c447e84.csv',
                    csvSeries: [[
                        displayTableFlag: false,
                        exclusionValues: 'Lines of Code (LOC)',
                        file: 'build/logs/phploc.csv',
                    group: 'phploc',
                    numBuilds: '20',
                    yaxisMinimum: '0'
                )
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'

                    withSonarQubeEnv('sonarqube-server') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Package Artifact') {
            steps {
                echo 'Checking ZIP archive integrity...'

                sh 'unzip -t todo.zip'

                echo 'Package details:'

                sh 'ls -lh todo.zip'

                echo 'Package created successfully.'
            }
        }
    }

    post {
        always {
            junit testResults: 'build/logs/junit.xml',
                  allowEmptyResults: true

            archiveArtifacts artifacts: 'build/logs/**,todo.zip',
                             allowEmptyArchive: true
        }

        success {
            echo 'PHP Todo build, tests, PHPLoc metrics, SonarQube analysis, Quality Gate and artifact packaging completed successfully.'
        }

        failure {
            echo 'PHP Todo pipeline failed. Check the failed stage and console output.'
        }
    }
}
                echo 'Creating PHP Todo deployment package...'
                sh 'zip -r todo.zip app artisan bootstrap config database public resources server.php storage vendor composer.json composer.lock'


                sh 'rm -f todo.zip'

                        sh "${scannerHome}/bin/sonar-scanner -Dproject.settings=sonar.properties"
            steps {
                timeout(time: 5, unit: 'MINUTES') {
        }

        stage('Quality Gate') {
                    }
                }
            }
                    style: 'line',
                    title: 'Lines of Code',
                    yaxis: 'Lines of Code',
                        inclusionFlag: 'OFF',
                        url: ''
                    description: 'PHP source lines measured by PHPLoc',

