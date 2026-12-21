
pipeline {
    agent {
        label 'php-todo-agent'
    }

    tools {
        jfrog 'jfrog-cli'
    }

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
                        sh "${scannerHome}/bin/sonar-scanner -Dproject.settings=sonar.properties"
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
                echo 'Creating PHP Todo deployment package...'

                sh 'rm -f todo.zip'

                sh 'zip -r todo.zip app artisan bootstrap config database public resources server.php storage vendor composer.json composer.lock'

                echo 'Checking ZIP archive integrity...'

                sh 'unzip -t todo.zip'

                echo 'Package details:'

                sh 'ls -lh todo.zip'

                echo 'Package created successfully.'
            }
        }

        stage('Upload Artifact to Artifactory') {
            steps {
                echo 'Uploading PHP Todo package to Artifactory...'

                jf "rt upload todo.zip 21todo-app-local/php-todo/${env.BUILD_NUMBER}/todo.zip --server-id=artifactory-server"

                echo 'Artifact upload command completed.'
            }
        }

        stage('JFrog Connection Test') {
            steps {
                echo 'Checking JFrog CLI version...'

                jf '-v'

                echo 'Testing Artifactory connection...'

                jf 'rt ping --server-id=artifactory-server'
            }
        }

        stage('Deploy to Development') {
            agent {
                label 'jenkins-controller'
            }

            steps {
                withCredentials([
                    string(
                        credentialsId: 'ansiblevaultpassword',
                        variable: 'ANSIBLE_VAULT_PASSWORD'
                    )
                ]) {
                    sh '''
                        set -eu

                        VAULT_PASS_FILE=$(mktemp)
                        chmod 600 "$VAULT_PASS_FILE"

                        trap 'rm -f "$VAULT_PASS_FILE"' EXIT

                        printf '%s' "$ANSIBLE_VAULT_PASSWORD" > "$VAULT_PASS_FILE"

                        cd /home/ubuntu/ansible-conf-mgt

                        /usr/bin/ansible-playbook \
                            -i inventory/dev.yml \
                            playbooks/deploy-todo.yml \
                            --private-key=/var/lib/jenkins/.ssh/ansible_jenkins \
                            --vault-password-file="$VAULT_PASS_FILE" \
                            -e "todo_build_number=${BUILD_NUMBER}"
                    '''
                }
            }
        }

        stage('Deploy to Staging') {
            agent {
                label 'jenkins-controller'
            }

            steps {
                withCredentials([
                    string(
                        credentialsId: 'ansiblevaultpassword',
                        variable: 'ANSIBLE_VAULT_PASSWORD'
                    )
                ]) {
                    sh '''
                        set -eu

                        VAULT_PASS_FILE=$(mktemp)
                        chmod 600 "$VAULT_PASS_FILE"

                        trap 'rm -f "$VAULT_PASS_FILE"' EXIT

                        printf '%s' "$ANSIBLE_VAULT_PASSWORD" > "$VAULT_PASS_FILE"

                        cd /home/ubuntu/ansible-conf-mgt

                        /usr/bin/ansible-playbook \
                            -i inventory/stage.yml \
                            playbooks/deploy-todo.yml \
                            --private-key=/var/lib/jenkins/.ssh/ansible_jenkins \
                            --vault-password-file="$VAULT_PASS_FILE" \
                            -e "todo_build_number=${BUILD_NUMBER}"
                    '''
                }
            }
        }

        stage('Production Approval') {
            agent {
                label 'jenkins-controller'
            }

            steps {
                timeout(time: 1, unit: 'HOURS') {
                    input(
                        message: "Approve deployment of PHP Todo build ${BUILD_NUMBER} to PRODUCTION?",
                        ok: 'Approve Production Deployment',
                        submitter: 'sola'
                    )
                }
            }
        }

        stage('Deploy to Production') {
            agent {
                label 'jenkins-controller'
            }

            steps {
                withCredentials([
                    string(
                        credentialsId: 'ansiblevaultpassword',
                        variable: 'ANSIBLE_VAULT_PASSWORD'
                    )
                ]) {
                    sh '''
                        set -eu

                        VAULT_PASS_FILE=$(mktemp)
                        chmod 600 "$VAULT_PASS_FILE"

                        trap 'rm -f "$VAULT_PASS_FILE"' EXIT

                        printf '%s' "$ANSIBLE_VAULT_PASSWORD" > "$VAULT_PASS_FILE"

                        cd /home/ubuntu/ansible-conf-mgt

                        /usr/bin/ansible-playbook \
                            -i inventory/prod.yml \
                            playbooks/deploy-todo.yml \
                            --private-key=/var/lib/jenkins/.ssh/ansible_jenkins \
                            --vault-password-file="$VAULT_PASS_FILE" \
                            -e "todo_build_number=${BUILD_NUMBER}"
                    '''
                }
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
            echo 'PHP Todo build, tests, PHPLoc metrics, SonarQube analysis, Quality Gate, artifact packaging, Artifactory upload, Development, Staging and Production deployment completed successfully.'
        }

        failure {
            echo 'PHP Todo pipeline failed. Check the failed stage and console output.'
        }
    }
}
