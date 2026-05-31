pipeline {
    agent any

    environment {
        APP_NAME = "${env.JOB_NAME.tokenize('/').last()}" 
    }

    stages {
        stage('Initialize Environment') {
            steps {
                script {
                    if (fileExists('.env')) {
                        def lines = readFile('.env').readLines()
                        for (line in lines) {
                            if (line && !line.startsWith('#')) {
                                def parts = line.split('=')
                                if (parts.length == 2) {
                                    env."${parts[0].trim()}" = parts[1].trim()
                                }
                            }
                        }
                    } else {
                        error "Pipeline halted: Local .env file missing!"
                    }
                }
            }
        }

        stage('Build & Image Tagging') {
            steps {
                script {
                    echo "Building: ${env.APP_NAME} for user: ${env.DOCKER_HUB_USER}"
                    appImage = docker.build("${env.DOCKER_HUB_USER}/${env.APP_NAME}:${env.BUILD_NUMBER}")
                }
            }
        }

        stage('Registry Push') {
            steps {
                script {
                    docker.withRegistry('https://docker.io', "${env.REGISTRY_CRED_ID}") {
                        appImage.push()
                        appImage.push("latest")
                    }
                }
            }
        }

        stage('Ansible Orchestration') {
            steps {
                echo "Deploying via Ansible using masked parameters..."
                sh """
                ansible-playbook /var/jenkins_home/ansible/master-deploy.yml \
                  -i localhost, -c local \
                  -e "workspace_path=${env.WORKSPACE}" \
                  -e "docker_hub_user=${env.DOCKER_HUB_USER}" \
                  -e "build_number=${env.BUILD_NUMBER}"
                """
            }
        }
    }
}

