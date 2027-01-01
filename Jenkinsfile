
pipeline {
    agent any

    // Environment variables
    environment {
        APP_NAME = 'calculator-ci'
        APP_REPO = 'https://github.com/Shray26/calculator-ci.git'
        APP_BRANCH = 'main'

        // Jenkins Secret Text credential
        API_TOKEN = credentials('api-token')

        // AWS SNS configuration
        SNS_TOPIC_ARN = 'arn:aws:sns:ap-south-1:970478133898:Email_notification'
        AWS_DEFAULT_REGION = 'ap-south-1'
    }

    // Pipeline parameters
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

        // 1. Checkout application source
        stage('Checkout') {
            steps {
                echo 'Checking out Java application...'

                dir('app') {
                    git branch: "${APP_BRANCH}",
                        url: "${APP_REPO}"
                }

                dir('app') {
                    sh 'ls -la'
                    sh 'test -f pom.xml'
                }

                stash(
                    name: 'app-source',
                    includes: 'app/**'
                )
            }
        }

        // 2. Build application
        stage('Build') {
            options {
                timeout(time: 10, unit: 'MINUTES')
                retry(2)
            }

            steps {
                echo "Building ${APP_NAME}"

                dir('app') {
                    sh 'java -version'
                    sh 'mvn -version'

                    sh 'mvn -B clean package -DskipTests'

                    archiveArtifacts(
                        artifacts: 'target/*.jar',
                        fingerprint: true
                    )
                }

                stash(
                    name: 'application-build',
                    includes: 'app/target/*.jar'
                )

                // Verify credential masking
                echo 'Testing secret credential masking'

                sh '''
                    echo "API Token: $API_TOKEN"
                '''
            }
        }

        // 3. Automated testing
        stage('Test') {

            when {
                expression {
                    return params.RUN_TESTS
                }
            }

            parallel {

                // Unit tests
                stage('Unit Tests') {
                    steps {
                        dir('unit-tests') {
                            unstash 'app-source'

                            dir('app') {
                                sh 'mvn -B test'
                            }
                        }
                    }

                    post {
                        always {
                            junit(
                                testResults: 'unit-tests/app/target/surefire-reports/*.xml',
                                allowEmptyResults: true
                            )
                        }
                    }
                }

                // Integration tests
                stage('Integration Tests') {
                    steps {
                        dir('integration-tests') {
                            unstash 'app-source'

                            dir('app') {
                                sh 'mvn -B verify'
                            }
                        }
                    }

                    post {
                        always {
                            junit(
                                testResults: 'integration-tests/app/target/failsafe-reports/*.xml',
                                allowEmptyResults: true
                            )
                        }
                    }
                }
            }
        }

        // 4. Deploy only from main
        stage('Deploy') {

            when {
                branch 'main'
            }

            input {
                message 'Do you approve deployment?'
                ok 'Approve Deployment'
            }

            steps {
                echo "Deployment approved for ${params.ENVIRONMENT}"

                unstash 'application-build'

                sh '''
                    echo "Application: $APP_NAME"
                    echo "Version: ${params.APP_VERSION}"
                    echo "Environment: ${params.ENVIRONMENT}"

                    ls -lh app/target/*.jar
                '''

                echo 'Deployment demonstration completed'
            }
        }
    }

    // Post-build notifications
    post {

        failure {
            echo 'Build failed! Sending SNS notification...'

            sh '''
                aws sns publish \
                --topic-arn "$SNS_TOPIC_ARN" \
                --subject "Jenkins Build FAILED" \
                --message "Job: ${JOB_NAME}, Build: ${BUILD_NUMBER}, URL: ${BUILD_URL}" \
                --region "$AWS_DEFAULT_REGION"
            '''
        }

        success {
            echo 'Build successful! Sending SNS notification...'

            sh '''
                aws sns publish \
                --topic-arn "$SNS_TOPIC_ARN" \
                --subject "Jenkins Build SUCCESS" \
                --message "Job: ${JOB_NAME}, Build: ${BUILD_NUMBER}, URL: ${BUILD_URL}" \
                --region "$AWS_DEFAULT_REGION"
            '''
        }

        always {
            echo 'Cleaning Jenkins workspace...'
            cleanWs()
        }
    }
}
