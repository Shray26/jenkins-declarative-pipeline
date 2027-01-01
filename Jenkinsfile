
pipeline {
    agent any

    // Environment variables and credentials
    environment {
        APP_NAME = 'calculator-ci'
        API_TOKEN = credentials('api-token')
    }

    // User-defined parameters
    parameters {
        string(
            name: 'APP_VERSION',
            defaultValue: '1.0.0',
            description: 'Application version'
        )

        choice(
            name: 'ENVIRONMENT',
            choices: ['dev', 'test', 'prod'],
            description: 'Select deployment environment'
        )

        booleanParam(
            name: 'RUN_TESTS',
            defaultValue: true,
            description: 'Run automated tests'
        )
    }

    stages {

        // 1. Checkout
        stage('Checkout') {
            steps {
                echo 'Checking out source code...'
                checkout scm
                sh 'git log -1 --oneline'
            }
        }

        // 2. Build
        stage('Build') {
            options {
                timeout(time: 10, unit: 'MINUTES')
                retry(2)
            }

            steps {
                echo "Building ${APP_NAME}"

                sh 'mvn -B clean package -DskipTests'

                // Archive build artifact
                archiveArtifacts(
                    artifacts: 'target/*.jar',
                    fingerprint: true
                )

                // Stash artifact for deployment
                stash(
                    name: 'application-build',
                    includes: 'target/*.jar'
                )

                // Test secret credential masking
                echo 'Testing Jenkins secret credential masking:'

                sh '''
                    echo "API Token: $API_TOKEN"
                '''
            }
        }

        // 3. Parallel testing
        stage('Test') {

            when {
                expression {
                    return params.RUN_TESTS
                }
            }

            parallel {

                // Unit testing
                stage('Unit Tests') {
                    steps {
                        echo 'Running Unit Tests...'

                        sh 'mvn -B test'
                    }

                    post {
                        always {
                            junit(
                                testResults: 'target/surefire-reports/*.xml',
                                allowEmptyResults: false
                            )
                        }
                    }
                }

                // Integration testing
                stage('Integration Tests') {
                    steps {
                        echo 'Running Integration Tests...'

                        sh 'mvn -B verify'
                    }

                    post {
                        always {
                            junit(
                                testResults: 'target/surefire-reports/*.xml,target/failsafe-reports/*.xml',
                                allowEmptyResults: true
                            )
                        }
                    }
                }
            }
        }

        // 4. Deploy
        stage('Deploy') {

            when {
                expression {
                    return env.BRANCH_NAME == 'main' ||
                           env.GIT_BRANCH == 'origin/main' ||
                           env.GIT_BRANCH == 'main'
                }
            }

            input {
                message 'Do you approve deployment?'
                ok 'Approve Deployment'
                submitter 'admin'
            }

            steps {
                echo "Deploying ${APP_NAME}"

                // Retrieve build artifact
                unstash 'application-build'

                sh '''
                    echo "Application: $APP_NAME"
                    echo "Version: ${params.APP_VERSION}"
                    echo "Environment: ${params.ENVIRONMENT}"

                    ls -lh target/*.jar
                '''

                echo 'Deployment completed successfully!'
            }
        }
    }

    // Post-build actions
    post {

        failure {
            echo 'Pipeline failed! Sending email notification...'

            emailext(
                subject: "FAILED: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: """
                    Jenkins Pipeline Failed.

                    Job: ${env.JOB_NAME}
                    Build: ${env.BUILD_NUMBER}
                    URL: ${env.BUILD_URL}
                """,
                to: 'your-email@example.com'
            )
        }

        success {
            echo 'Pipeline completed successfully!'
        }

        always {
            echo 'Cleaning Jenkins workspace...'
            cleanWs()
        }
    }
}

