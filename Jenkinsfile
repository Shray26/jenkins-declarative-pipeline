
pipeline {
    agent any

    environment {
        APP_NAME = 'calculator-ci'
        APP_REPO = 'https://github.com/Shray26/calculator-ci.git'
        APP_BRANCH = 'main'

        JAVA17_HOME = '/usr/lib/jvm/java-17-openjdk-amd64'

        SNS_TOPIC_ARN = 'arn:aws:sns:ap-south-1:970478133898:Email_notification'
        AWS_DEFAULT_REGION = 'ap-south-1'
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
            description: 'Run unit tests'
        )
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(
            numToKeepStr: '10',
            artifactNumToKeepStr: '5'
        ))
    }

    stages {

        // 1. CHECKOUT APPLICATION
        stage('Checkout') {
            steps {
                echo 'Checking out Java application...'

                dir('app') {
                    git branch: "${APP_BRANCH}",
                        url: "${APP_REPO}"
                }

                dir('app/calculator-ci') {
                    sh '''
                        echo "Checking project structure..."
                        ls -la
                        test -f pom.xml
                    '''
                }

                stash name: 'app-source',
                    includes: 'app/**'
            }
        }

        // 2. BUILD APPLICATION
        stage('Build') {
            options {
                timeout(time: 10, unit: 'MINUTES')
            }

            steps {
                echo "Building ${APP_NAME} with Java 17"

                dir('app/calculator-ci') {
                    withEnv([
                        "JAVA_HOME=${JAVA17_HOME}",
                        "PATH+JAVA17=${JAVA17_HOME}/bin"
                    ]) {
                        sh '''
                            echo "Checking Java..."
                            java -version
                            javac -version

                            echo "Checking Maven..."
                            mvn -version

                            echo "Building application..."
                            mvn -B clean package -DskipTests
                        '''
                    }
                }

                archiveArtifacts(
                    artifacts: 'app/calculator-ci/target/*.jar',
                    fingerprint: true
                )

                stash name: 'app-artifact',
                    includes: 'app/calculator-ci/target/*.jar'
            }
        }

        // 3. UNIT TESTING
        stage('Unit Tests') {
            when {
                expression {
                    return params.RUN_TESTS
                }
            }

            steps {
                echo 'Running unit tests...'

                dir('unit-tests') {
                    unstash 'app-source'

                    dir('app/calculator-ci') {
                        withEnv([
                            "JAVA_HOME=${JAVA17_HOME}",
                            "PATH+JAVA17=${JAVA17_HOME}/bin"
                        ]) {
                            sh '''
                                java -version
                                mvn -B clean test
                            '''
                        }
                    }
                }
            }

            post {
                always {
                    junit(
                        testResults: 'unit-tests/app/calculator-ci/target/surefire-reports/*.xml',
                        allowEmptyResults: false
                    )
                }
            }
        }

        // 4. DEPLOYMENT
        stage('Deploy') {
            steps {
                script {
                    input(
                        message: "Approve deployment to ${params.ENVIRONMENT}?",
                        ok: 'Approve Deployment'
                    )
                }

                unstash 'app-artifact'

                echo "Preparing deployment to ${params.ENVIRONMENT}"

                sh '''
                    echo "Generated application artifact:"
                    ls -lh app/calculator-ci/target/*.jar
                '''

                echo "Deployment approval completed."
                echo "Environment: ${params.ENVIRONMENT}"
            }
        }
    }

    // POST BUILD ACTIONS
    post {

        success {
            echo 'Pipeline completed successfully.'

            sh '''
                aws sns publish \
                    --topic-arn "$SNS_TOPIC_ARN" \
                    --region "$AWS_DEFAULT_REGION" \
                    --subject "Jenkins SUCCESS: ${JOB_NAME}" \
                    --message "Build ${BUILD_NUMBER} of ${JOB_NAME} completed successfully."
            '''
        }

        failure {
            echo 'Pipeline failed.'

            sh '''
                aws sns publish \
                    --topic-arn "$SNS_TOPIC_ARN" \
                    --region "$AWS_DEFAULT_REGION" \
                    --subject "Jenkins FAILURE: ${JOB_NAME}" \
                    --message "Build ${BUILD_NUMBER} of ${JOB_NAME} failed. Check Jenkins console output."
            '''
        }

        always {
            echo 'Cleaning Jenkins workspace...'
            cleanWs()
        }
    }
}
