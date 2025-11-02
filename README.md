# Hello DevOps - Docker + Jenkins CI/CD Pipeline

A simple web application demonstrating CI/CD integration with Docker and Jenkins.

## Project Structure

```
.
├── app.py              # Flask web application
├── requirements.txt    # Python dependencies
├── Dockerfile         # Docker image configuration
├── Jenkinsfile        # Jenkins pipeline configuration
├── .dockerignore     # Files to ignore in Docker build
└── README.md         # This file
```

## Features

- Simple Flask web application displaying "Hello DevOps!"
- Containerized with Docker
- Automated CI/CD pipeline with Jenkins
- Beautiful, modern UI with animations

## Prerequisites

- Docker installed and running
- Jenkins installed and running
- Docker plugin installed in Jenkins
- Python 3.11+ (for local development)

## Setup Instructions

### 1. Local Development (Optional)

```bash
# Install dependencies
pip install -r requirements.txt

# Run the application
python app.py

# Access at http://localhost:5000
```

### 2. Docker Build and Run (Manual)

```bash
# Build the Docker image
docker build -t hello-devops-app:latest .

# Run the container
docker run -d -p 8080:5000 --name hello-devops-container hello-devops-app:latest

# Access at http://localhost:8080

# Stop and remove container
docker stop hello-devops-container
docker rm hello-devops-container
```

### 3. Jenkins Pipeline Setup

#### Option A: Using Jenkinsfile (Pipeline as Code)

1. **Create a new Jenkins Pipeline job:**
   - Go to Jenkins → New Item
   - Select "Pipeline"
   - Name it "Hello-DevOps-Pipeline"

2. **Configure the Pipeline:**
   - In Pipeline definition, select "Pipeline script from SCM"
   - SCM: Git (or your version control)
   - Repository URL: Your repository URL
   - Script Path: `Jenkinsfile` (default)
   - Branch: `*/main` or `*/master`

3. **Run the Pipeline:**
   - Click "Build Now"
   - Monitor the build progress in the console output
   - Access the application at `http://localhost:8080` after successful build

#### Option B: Creating a Freestyle Job

1. **Create a new Freestyle project:**
   - Go to Jenkins → New Item
   - Select "Freestyle project"
   - Name it "Hello-DevOps-Freestyle"

2. **Configure Build Steps:**
   - Add build step: "Execute shell"
   - Add the following commands:
   ```bash
   # Build Docker image
   docker build -t hello-devops-app:latest .
   docker tag hello-devops-app:latest hello-devops-app:${BUILD_NUMBER}
   
   # Stop and remove existing container
   docker stop hello-devops-container || true
   docker rm hello-devops-container || true
   
   # Run new container
   docker run -d -p 8080:5000 --name hello-devops-container hello-devops-app:latest
   
   # Wait for container to start
   sleep 5
   
   # Health check
   curl -f http://localhost:8080/health || exit 1
   ```

3. **Run the Job:**
   - Click "Build Now"
   - Check console output for success

## Jenkins Configuration Notes

### Important: Docker Access

Jenkins needs permission to run Docker commands:

**Linux/Mac:**
```bash
# Add Jenkins user to docker group
sudo usermod -aG docker jenkins
# Or use sudo in Jenkins commands
```

**Windows:**
- Ensure Docker Desktop is running
- Jenkins should run with appropriate permissions

### Port Configuration

- Container internal port: `5000`
- Host port mapping: `8080`
- Change `HOST_PORT` in Jenkinsfile if needed

## Verifying the Setup

1. **Check Jenkins Build:**
   - Green build status ✅
   - Console output shows all stages completed

2. **Check Container:**
   ```bash
   docker ps | grep hello-devops-container
   ```

3. **Access Application:**
   - Open browser: `http://localhost:8080`
   - You should see the "Hello DevOps!" page

4. **Health Check:**
   ```bash
   curl http://localhost:8080/health
   # Should return: {"status":"healthy"}
   ```

## Screenshots Guide

Take screenshots of:

1. **Jenkins Build Success:**
   - Dashboard showing green build
   - Console output showing successful pipeline stages
   - Build history with success indicator

2. **Container Output:**
   - Browser showing `http://localhost:8080` with "Hello DevOps!" page
   - Container logs: `docker logs hello-devops-container`

3. **Docker Status:**
   - `docker ps` showing running container
   - `docker images` showing built image

## Troubleshooting

### Container won't start
- Check if port 8080 is already in use: `lsof -i :8080` or `netstat -an | grep 8080`
- Check Docker logs: `docker logs hello-devops-container`

### Jenkins build fails
- Ensure Docker daemon is running
- Check Jenkins has Docker permissions
- Review Jenkins console output for errors

### Can't access application
- Verify container is running: `docker ps`
- Check port mapping: `docker port hello-devops-container`
- Verify firewall settings

## Cleanup

```bash
# Stop and remove container
docker stop hello-devops-container
docker rm hello-devops-container

# Remove image (optional)
docker rmi hello-devops-app:latest
```

## Next Steps

- Add automated testing stage
- Push images to Docker Hub
- Deploy to production environment
- Add notification stages (email, Slack, etc.)
- Implement blue-green deployment

## License

This is a demonstration project for educational purposes.

