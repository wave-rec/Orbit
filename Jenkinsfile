pipeline {
    agent any

    options {
        timestamps()
    }

    environment {
        BE_DIR = 'BE'
    }

    stages {
        stage('Initialize & Log') {
            steps {
                script {
                    echo "========================================================"
                    echo "[CI] Build started"
                    echo "Build number: #${env.BUILD_NUMBER}"
                    echo "Workspace: ${env.WORKSPACE}"
                    echo "========================================================"
                }
            }
        }

        stage('Git Update') {
            steps {
                checkout scm
                script {
                    if (env.GIT_BRANCH) {
                        env.BRANCH_NAME = env.GIT_BRANCH.replace('origin/', '')
                    }
                    echo "[GIT] Branch: ${env.BRANCH_NAME}"
                    sh 'git log -1 --pretty=format:"%h - %an : %s" --graph'
                }
            }
        }

        stage('Backend Test') {
            when { changeset "${BE_DIR}/**" }
            steps {
                dir("${BE_DIR}") {
                    echo "[Test] Backend changes detected"
                    echo "[Test] skipped (configure pytest in CI as needed)"
                }
            }
        }

        stage('Deploy Backend') {
            when {
                expression {
                    return env.BRANCH_NAME == 'master' || env.BRANCH_NAME == 'develop' || env.BRANCH_NAME == 'main'
                }
            }
            steps {
                script {
                    echo "========================================================"
                    echo "[Deploy] Target branch: ${env.BRANCH_NAME}"
                    echo "Set APP_ENV_FILE to your secret .env path on the deploy host."
                    echo "========================================================"
                    sh 'docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}" || true'
                    sh 'APP_ENV_FILE="${APP_ENV_FILE:-.env}" docker compose up -d --build api || true'
                    sh 'docker image prune -f || true'
                }
            }
        }
    }

    post {
        success {
            echo "[CI] Success"
        }
        failure {
            echo "[CI] Failed"
        }
    }
}
