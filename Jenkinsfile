
pipeline {
    agent any

    environment {
        APP_NAME = 'calculator-ci'
        APP_REPO = 'https://github.com/Shray26/calculator-ci.git'
        APP_BRANCH = 'main'
        API_TOKEN = credentials('api-token')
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
            description: 'Deployment environment'
        )

        booleanParam(
            name: 'RUN_TESTS',
            defaultValue: true,
            description: 'Run automated tests'
        )
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out Java application'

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

        stage('Build') {
            options {
                timeout(time: 10, unit: 'MINUTES')
                retry(2)
            }

            steps {
                dir('app') {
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

                sh '''
                    echo "API Token: $API_TOKEN"
                '''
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

        stage('Deploy') {
            when {
                branch 'main'
            }

            input {
                message 'Approve production deployment?'
                ok 'Approve'
            }

            steps {
                unstash 'application-build'

                echo "Deploying ${APP_NAME}"
                echo "Version: ${params.APP_VERSION}"
                echo "Environment: ${params.ENVIRONMENT}"

                sh 'ls -lh app/target/*.jar'

                echo 'Deployment demonstration completed'
            }
        }
    }

    post {
        failure {
            emailext(
                subject: "FAILED: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: "Build failed. Check ${env.BUILD_URL}",
                to: '26shreyasgs@gmail.com'
            )
        }

        success {
            echo 'Pipeline successful!'
        }

        always {
            cleanWs()
        }
    }
}
