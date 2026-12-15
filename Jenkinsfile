
pipeline {

    agent any

    trrigers {
        githubPush()
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 30, unit: 'MINUTES')
        buildDiscarder(logRotator(
            numToKeepStr: '20',
            artifactNumToKeepStr: '10'
        ))
    }

    environment {
        APP_NAME = 'opentelemetry-ecommerce'
        GIT_REPOSITORY = 'https://github.com/devranj/opentelemetry-EcommerceApp.git'
    }
//checkin the pipeline.
    stages {

        stage('01 - Environment Verification') {
            steps {
                echo 'Checking Jenkins Execution Environment'

                sh '''
                    echo "Jenkins User:"
                    whoami

                    echo "Workspace:"
                    pwd

                    echo "Git Version:"
                    git --version

                    echo "Operating System:"
                    uname -a
                '''
            }
        }

        stage('02 - GitHub Checkout') {
            steps {
                echo 'Checking out OpenTelemetry Ecommerce source code'

                git branch: 'panda-opentelementry-dev',
                    //credentialsId: 'opentelemetry-ecommerce-dev',
                    url: 'https://github.com/devranj/opentelemetry-EcommerceApp.git'
            }
        }

        stage('03 - Git Repository Verification') {
            steps {
                sh '''
                    echo "Current Branch:"
                    git branch --show-current

                    echo "Latest Commit:"
                    git log -1 --oneline

                    echo "Commit SHA:"
                    git rev-parse HEAD

                    echo "Working Tree Status:"
                    git status --short
                '''
            }
        }

        stage('04 - Repository Structure Validation') {
            steps {
                sh '''
                    echo "Repository Root:"
                    ls -lah

                    echo "Application Source:"
                    test -d src

                    echo "Test Directory:"
                    test -d test

                    echo "Docker Compose Configuration:"
                    test -f compose.yaml

                    echo "Makefile:"
                    test -f Makefile

                    echo "Repository validation successful"
                '''
            }
        }

        stage('05 - Docker Environment Verification') {
            steps {
                sh '''
                    echo "Docker Version:"
                    docker --version

                    echo "Docker Compose Version:"
                    docker compose version
                '''
            }
        }

        stage('06 - Docker Compose Configuration Validation') {
            steps {
                sh '''
                    echo "Validating Docker Compose configuration"

                    docker compose config -q

                    echo "Available Services:"
                    docker compose config --services

                    echo "Available Images:"
                    docker compose config --images
                '''
            }
        }

        stage('07 - Build Environment Summary') {
            steps {
                sh '''
                    echo "Application: opentelemetry-ecommerce"

                    echo "Git Commit:"
                    git rev-parse --short HEAD

                    echo "Workspace:"
                    pwd

                    echo "Pipeline validation completed"
                '''
            }
        }
    }

    post {

        success {
            echo 'OpenTelemetry Ecommerce CI Foundation Completed Successfully'
        }

        failure {
            echo 'Pipeline Failed. Check Jenkins Console Output'
        }

        always {
            echo 'Jenkins Pipeline Execution Completed'
        }
    }
}
