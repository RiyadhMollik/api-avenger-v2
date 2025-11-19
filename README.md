# Hello World Express Server with Jenkins CI/CD

A simple Node.js Express server with Docker containerization and Jenkins CI/CD pipeline.

## Project Structure

```
.
├── server.js           # Express application
├── package.json        # Node.js dependencies
├── Dockerfile          # Docker configuration
├── .dockerignore       # Docker ignore file
├── Jenkinsfile         # Jenkins pipeline configuration
└── README.md          # This file
```

## Prerequisites

- Node.js (v18 or higher)
- Docker
- Jenkins (with Docker and NodeJS plugins)

## Local Development

### 1. Install Dependencies

```bash
npm install
```

### 2. Run the Server

```bash
npm start
```

The server will start on `http://localhost:3000`

### 3. Test the Endpoints

- **Root endpoint**: `http://localhost:3000/`
  ```bash
  curl http://localhost:3000/
  ```
  
- **Health check**: `http://localhost:3000/health`
  ```bash
  curl http://localhost:3000/health
  ```

## Docker

### Build Docker Image

```bash
docker build -t hello-world-express .
```

### Run Docker Container

```bash
docker run -d -p 3000:3000 --name hello-world-app hello-world-express
```

### Stop and Remove Container

```bash
docker stop hello-world-app
docker rm hello-world-app
```

## Jenkins CI/CD Setup

### 1. Jenkins Prerequisites

Install the following Jenkins plugins:
- Docker Pipeline
- NodeJS Plugin
- Git Plugin

### 2. Configure Docker Hub Credentials

1. Go to Jenkins → Manage Jenkins → Manage Credentials
2. Add new credentials:
   - Kind: Username with password
   - ID: `dockerhub-credentials`
   - Username: Your Docker Hub username
   - Password: Your Docker Hub password/token

### 3. Update Jenkinsfile

Edit the `Jenkinsfile` and replace:
```groovy
DOCKER_IMAGE_NAME = 'your-dockerhub-username/hello-world-express'
```
with your actual Docker Hub username.

### 4. Create Jenkins Pipeline Job

1. New Item → Pipeline
2. Configure:
   - **Pipeline Definition**: Pipeline script from SCM
   - **SCM**: Git
   - **Repository URL**: Your Git repository URL
   - **Script Path**: Jenkinsfile

### 5. Run the Pipeline

Click "Build Now" to trigger the pipeline.

## Pipeline Stages

1. **Checkout**: Clone the repository
2. **Build**: Install Node.js dependencies
3. **Test**: Run tests
4. **Build Docker Image**: Create Docker image
5. **Push Docker Image**: Push to Docker Hub
6. **Deploy**: Run the container
7. **Verify Deployment**: Health check

## Environment Variables

- `PORT`: Server port (default: 3000)
- `DOCKER_IMAGE_NAME`: Docker image name
- `DOCKER_CREDENTIALS_ID`: Jenkins credentials ID

## API Endpoints

### GET /

Returns a hello world message with timestamp.

**Response:**
```json
{
  "message": "Hello World!",
  "timestamp": "2025-11-19T10:30:00.000Z",
  "version": "1.0.0"
}
```

### GET /health

Health check endpoint.

**Response:**
```json
{
  "status": "healthy"
}
```

## Troubleshooting

### Jenkins Pipeline Fails

- Verify Docker is installed and running on Jenkins agent
- Check Docker Hub credentials are configured correctly
- Ensure Jenkins has permissions to run Docker commands

### Container Won't Start

- Check if port 3000 is available
- View container logs: `docker logs hello-world-app`
- Verify Docker image was built successfully

### Application Not Accessible

- Check if container is running: `docker ps`
- Verify port mapping: `docker port hello-world-app`
- Check firewall settings

## License

ISC
