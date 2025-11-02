pipeline {
    agent any
    
    environment {
        IMAGE_NAME = 'hello-devops-app'
        CONTAINER_NAME = 'hello-devops-container'
        DOCKER_PORT = '5000'
        HOST_PORT = '8080'
    }
    
    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out code...'
                // Code is already in workspace for Jenkins
            }
        }
        
        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image...'
                script {
                    // Build the Docker image
                    sh """
                        docker build -t ${IMAGE_NAME}:latest .
                        docker tag ${IMAGE_NAME}:latest ${IMAGE_NAME}:${BUILD_NUMBER}
                    """
                }
            }
            post {
                success {
                    echo "Docker image built successfully: ${IMAGE_NAME}:latest"
                }
                failure {
                    echo "Failed to build Docker image"
                    currentBuild.result = 'FAILURE'
                }
            }
        }
        
        stage('Stop Existing Container') {
            steps {
                echo 'Stopping existing container if running...'
                script {
                    sh """
                        docker stop ${CONTAINER_NAME} || true
                        docker rm ${CONTAINER_NAME} || true
                    """
                }
            }
        }
        
        stage('Run Container') {
            steps {
                echo 'Running Docker container...'
                script {
                    // Run the container
                    sh """
                        docker run -d \
                            --name ${CONTAINER_NAME} \
                            -p ${HOST_PORT}:${DOCKER_PORT} \
                            ${IMAGE_NAME}:latest
                    """
                }
            }
            post {
                success {
                    echo "Container started successfully!"
                    echo "Access the app at: http://localhost:${HOST_PORT}"
                }
                failure {
                    echo "Failed to start container"
                    currentBuild.result = 'FAILURE'
                }
            }
        }
        
        stage('Health Check') {
            steps {
                echo 'Checking container health...'
                script {
                    // Wait a bit for container to start
                    sleep(time: 5, unit: 'SECONDS')
                    
                    // Check if container is running
                    def containerRunning = sh(
                        script: "docker ps | grep ${CONTAINER_NAME}",
                        returnStatus: true
                    )
                    
                    if (containerRunning == 0) {
                        echo "✅ Container is running!"
                        // Optional: Test the health endpoint
                        sh """
                            curl -f http://localhost:${HOST_PORT}/health || echo "Health check endpoint not responding"
                        """
                    } else {
                        echo "❌ Container is not running"
                        currentBuild.result = 'FAILURE'
                    }
                }
            }
        }
    }
    
    post {
        always {
            echo 'Pipeline execution completed'
            // Clean up on failure (optional)
            script {
                if (currentBuild.result == 'FAILURE') {
                    sh """
                        docker stop ${CONTAINER_NAME} || true
                        docker rm ${CONTAINER_NAME} || true
                    """
                }
            }
        }
        success {
            echo """
            ============================================
            ✅ BUILD SUCCESS!
            ============================================
            Your Hello DevOps app is running at:
            http://localhost:${HOST_PORT}
            
            Container Name: ${CONTAINER_NAME}
            Image Name: ${IMAGE_NAME}:latest
            ============================================
            """
        }
    }
}

