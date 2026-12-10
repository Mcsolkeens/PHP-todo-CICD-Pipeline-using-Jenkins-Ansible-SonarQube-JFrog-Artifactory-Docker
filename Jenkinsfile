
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

        stage('PHPLoc Metrics') {
            steps {
                plot(
                    csvFileName: 'plot-a70bbb27-d7ec-45ff-b838-5e416c447e84.csv',
                    csvSeries: [[
                        displayTableFlag: false,
                        exclusionValues: 'Lines of Code (LOC)',
                        file: 'build/logs/phploc.csv',
                        inclusionFlag: 'OFF',
                        url: ''
                    ]],
                    description: 'PHP source lines measured by PHPLoc',
                    group: 'phploc',
                    numBuilds: '20',
                    style: 'line',
                    title: 'Lines of Code',
                    yaxis: 'Lines of Code',
                    yaxisMinimum: '0'
                )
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

        stage('Package Artifact') {
            steps {
                sh '''
                    echo "Creating PHP Todo deployment package..."

                    rm -f todo.zip

                    zip -r todo.zip \
                        app \
                        artisan \
                        bootstrap \
                        config \
                        database \
                        public \
                        resources \
                        server.php \
                        storage \
                        vendor \
                        composer.json \
                        composer.lock

                    echo "Checking ZIP archive integrity..."
                    unzip -t todo.zip

                    echo "Package details:"
                    ls -lh todo.zip

                    echo "Package contents:"
                    unzip -l todo.zip
                '''
    post {
        always {
            junit(
                testResults: 'build/logs/junit.xml',
                allowEmptyResults: true
            )

            archiveArtifacts(
                artifacts: 'build/logs/**,todo.zip',

        success {
            echo 'PHP Todo build, tests, PHPLoc metrics, SonarQube analysis, Quality Gate and artifact packaging completed successfully.'
        }

        failure {
            echo 'PHP Todo pipeline failed. Check the failed stage and console output.'
        }
    }
}
                allowEmptyArchive: true
            )
        }

