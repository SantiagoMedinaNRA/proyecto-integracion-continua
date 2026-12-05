// ======================================================================
// Pipeline Declarativo - Potter Academy CI/CD
// Stages: Checkout, Build, Test, Publish, Post
// ======================================================================

pipeline {
    agent any
    
    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 10, unit: 'MINUTES')
        timestamps()
    }
    
    environment {
        VERSION = "1.0.2"
        API_IMAGE = "sanmedi27/potter-api:${VERSION}.${env.BUILD_NUMBER}-jenkins"
        WEB_IMAGE = "sanmedi27/potter-web:${VERSION}.${env.BUILD_NUMBER}-jenkins"
    }
    
    stages {
        stage('Checkout') {
            steps {
                echo "[CHECKOUT] Starting code download..."
                checkout scm
                sh 'git log --oneline -1'
                echo "[CHECKOUT] Successfully downloaded"
            }
        }
        
        stage('Build') {
            steps {
                echo "[BUILD] Building Docker images..."
                script {
                    sh '''
                        echo "[BUILD] Building Api image: ${API_IMAGE}"
                        docker build -f Api/Dockerfile -t ${API_IMAGE} .
                        echo "[BUILD] Api image built successfully"
                        
                        echo "[BUILD] Building Web image: ${WEB_IMAGE}"
                        docker build -f Web/Dockerfile -t ${WEB_IMAGE} .
                        echo "[BUILD] Web image built successfully"
                    '''
                }
            }
        }
        
        stage('Test') {
            steps {
                echo "[TEST UNIT] Running unit tests..."
                sh '''
                    echo "[TEST UNIT] Testing Api..."
                    dotnet test Tests/Api.UnitTests -c Release --verbosity minimal
                    
                    echo "[TEST UNIT] Testing Web..."
                    dotnet test Tests/Web.UnitTests -c Release --verbosity minimal
                '''
                
                echo "[TEST INTEGRATION] Starting integration tests..."
                sh '''
                    echo "[TEST INTEGRATION] Bringing up docker compose..."
                    docker compose --env-file .env.ci up -d --build

                    echo "[TEST INTEGRATION] Waiting for Api to answer from the Web container..."
                    for i in $(seq 1 30); do
                        if docker exec potter-web curl -fs http://api:8000/health; then
                            echo ""
                            echo "[TEST INTEGRATION] Web -> Api by service name OK"
                            exit 0
                        fi
                        sleep 2
                    done

                    echo "[TEST INTEGRATION] Web could not reach Api after 60s"
                    docker compose --env-file .env.ci logs api
                    exit 1
                '''
            }
        }

        stage('Publish') {
            when {
                expression {
                    env.GIT_BRANCH == 'origin/main' || env.GIT_BRANCH == 'main'
                }
            }
            steps {
                echo "[PUBLISH] Publishing images to Docker Hub..."
                script {
                    docker.withRegistry('https://index.docker.io/v1/', 'dockerhub-jenkins') {
                        echo "[PUBLISH] Pushing ${API_IMAGE}"
                        docker.image(env.API_IMAGE).push()

                        echo "[PUBLISH] Pushing ${WEB_IMAGE}"
                        docker.image(env.WEB_IMAGE).push()
                    }
                }
                echo "[PUBLISH] Images published successfully"
            }
        }
    }
    
    post {
        always {
            echo "[CLEANUP] Cleaning up resources..."
            sh '''
                docker compose --env-file .env.ci down 2>/dev/null || true
                echo "[CLEANUP] Docker compose cleaned up"
                docker image rm ${API_IMAGE} ${WEB_IMAGE} 2>/dev/null || true
                echo "[CLEANUP] Build images removed"
            '''
        }
        
        success {
            echo "[SUCCESS] Build ${env.BUILD_NUMBER} PASSED"
            echo "[SUCCESS] Api Image: ${env.API_IMAGE}"
            echo "[SUCCESS] Web Image: ${env.WEB_IMAGE}"
        }
        
        failure {
            echo "[FAILURE] Build ${env.BUILD_NUMBER} FAILED"
            echo "[FAILURE] Check the log above for details"
        }
    }
}
