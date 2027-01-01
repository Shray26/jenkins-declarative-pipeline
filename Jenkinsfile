
pipeline {
    agent any

    environment {
        APP_NAME = 'calculator-ci'
        APP_REPO = 'https://github.com/Shray26/calculator-ci.git'
        APP_BRANCH = 'main'

        API_TOKEN = credentials('api-token')

        SNS_TOPIC_ARN = 'arn:aws:sns:ap-south-1:970478133898:Email_notification'
        AWS_DEFAULT_REGION = 'ap-south-1'

        // Use Java 17 for Maven builds.
        JAVA17_HOME = '/usr/lib/jvm/java-17-openjdk-amd64'
    }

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

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out Java application...'

                dir('app') {
                    git branch: "${APP_BRANCH}",
                        url: "${APP_REPO}"
                }

                dir('app/calculator-ci') {
                    sh 'ls -la'
                    sh 'test -f pom.xml'
                }

                stash(
                    name: 'app-source',
                    includes: 'app/**'
                )
            }
        }

        stage('Build') {
            options {
                timeout(time: 10, unit: 'MINUTES')
                retry(2)
            }

            steps {
                echo "Building ${APP_NAME} with Java 17"

                dir('app/calculator-ci') {
                    withEnv([
                        "JAVA_HOME=${JAVA17_HOME}",
                        "PATH+JAVA17=${JAVA17_HOME}/bin"
                    ]) {
                        sh '''
                            echo "Checking Java configuration..."
                            java -version
                            javac -version
                            mvn -version

                            echo "Building application..."
                            mvn -B clean package -DskipTests
                        '''

                        archiveArtifacts(
                            artifacts: 'target/*.jar',
                            fingerprint: true
                        )
                    }
                }

                stash(
                    name: 'application-build',
                    includes: 'app/calculator-ci/target/*.jar'
                )
            }
        }

        stage('Test') {
            when {
                expression {
                    return params.RUN_TESTS
                }
            }

            parallel {

                stage('Unit Tests') {
                    steps {
                        dir('unit-tests') {
                            unstash 'app-source'

                            dir('app/calculator-ci') {
                                withEnv([
                                    "JAVA_HOME=${JAVA17_HOME}",
                                    "PATH+JAVA17=${JAVA17_HOME}/bin"
                                ]) {
                                    sh '''
                                        java -version
                                        mvn -B test
                                    '''
                                }
                            }
                        }
                    }

                    post {
                        always {
                            junit(
                                testResults: 'unit-tests/app/calculator-ci/target/surefire-reports/*.xml',
                                allowEmptyResults: true
                            )
                        }
                    }
                }

                stage('Integration Tests') {
                    steps {
                        dir('integration-tests') {
                            unstash 'app-source'

                            dir('app/calculator-ci') {
                                withEnv([
                                    "JAVA_HOME=${JAVA17_HOME}",
                                    "PATH+JAVA17=${JAVA17_HOME}/bin"
                                ]) {
                                    sh '''
                                        java -version
                                        mvn -B verify
                                    '''
                                }
                            }
                        }
                    }

                    post {
                        always {
                            junit(
                                testResults: 'integration-tests/app/calculator-ci/target/failsafe-reports/*.xml',
                                allowEmptyResults: true
                            )
                        }
                    }
                }
            }
        }

        stage('Deploy') {
            steps {
                script {
                    input(
                        message: "Approve deployment to ${params.ENVIRONMENT}?",
                        ok: 'Approve Deployment'
                    )

                    echo "Preparing deployment for ${APP_NAME}"

                    unstash 'application-build'

                    sh '''
                        echo "Application: $APP_NAME"
                        echo "Version: ${params.APP_VERSION}"
                        echo "Environment: ${params.ENVIRONMENT}"

                        ls -lh app/calculator-ci/target/*.jar
                    '''

                    echo 'Deployment demonstration completed!'
                }
            }
        }
    }

    post {
        failure {
            echo 'Pipeline failed! Sending SNS notification...'

            sh '''
                aws sns publish \
                    --topic-arn "$SNS_TOPIC_ARN" \
                    --subject "Jenkins Build FAILED" \
                    --message "Job: ${JOB_NAME}, Build: ${BUILD_NUMBER}, URL: ${BUILD_URL}" \
                    --region "$AWS_DEFAULT_REGION"
            '''
        }

        success {
            echo 'Pipeline successful! Sending SNS notification...'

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
