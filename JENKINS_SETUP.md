# Jenkins Setup Guide for Hello World Express

## Step 1: Install Jenkins and Dependencies

Run the setup script:

```bash
chmod +x jenkins-setup.sh
./jenkins-setup.sh
```

This will:
- Install Java 17
- Install Jenkins
- Install Docker (if not already installed)
- Start Jenkins service

## Step 2: Initial Jenkins Setup

1. Open your browser and go to `http://localhost:8080`

2. Copy the initial admin password shown in the terminal (or get it with):
   ```bash
   sudo cat /var/lib/jenkins/secrets/initialAdminPassword
   ```

3. Paste the password and click "Continue"

4. Select "Install suggested plugins"

5. Create your first admin user

6. Keep the default Jenkins URL (`http://localhost:8080`)

## Step 3: Install Required Plugins (Manual Method via UI)

1. Go to: **Manage Jenkins** → **Plugins** → **Available plugins**

2. Search and install these plugins:
   - **Docker Pipeline**
   - **NodeJS Plugin**
   
3. Click "Install without restart"

4. Check "Restart Jenkins when installation is complete"

## Step 4: Configure Docker Hub Credentials

1. Go to: **Manage Jenkins** → **Credentials** → **System** → **Global credentials (unrestricted)**

2. Click **Add Credentials**

3. Fill in:
   - **Kind**: Username with password
   - **Username**: Your Docker Hub username
   - **Password**: Your Docker Hub password or access token
   - **ID**: `dockerhub-credentials`
   - **Description**: Docker Hub credentials

4. Click **Create**

## Step 5: Update Jenkinsfile

Edit `Jenkinsfile` and replace:
```groovy
DOCKER_IMAGE_NAME = 'your-dockerhub-username/hello-world-express'
```

With your actual Docker Hub username:
```groovy
DOCKER_IMAGE_NAME = 'YOUR_DOCKERHUB_USERNAME/hello-world-express'
```

## Step 6: Create a Git Repository (if not already done)

```bash
cd "/media/riyadh/New Volume1/projects/hackathon practice"
git init
git add .
git commit -m "Initial commit: Hello World Express with Jenkins CI/CD"
```

If using GitHub:
```bash
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git branch -M main
git push -u origin main
```

## Step 7: Create Jenkins Pipeline Job

1. From Jenkins Dashboard, click **New Item**

2. Enter name: `hello-world-express`

3. Select **Pipeline** and click **OK**

4. Under **Pipeline** section:
   - **Definition**: Pipeline script from SCM
   - **SCM**: Git
   - **Repository URL**: Your Git repository URL
     - For GitHub: `https://github.com/YOUR_USERNAME/YOUR_REPO.git`
     - For local: `file:///media/riyadh/New Volume1/projects/hackathon practice`
   - **Branch Specifier**: `*/main` (or `*/master`)
   - **Script Path**: `Jenkinsfile`

5. Click **Save**

## Step 8: Run the Pipeline

1. Click **Build Now**

2. Watch the pipeline stages execute:
   - Checkout
   - Build
   - Test
   - Build Docker Image
   - Push Docker Image
   - Deploy
   - Verify Deployment

## Alternative: Install Plugins via CLI

If you prefer using CLI:

```bash
chmod +x jenkins-configure.sh
./jenkins-configure.sh
```

Then follow the instructions to get your API token and install plugins.

## Troubleshooting

### Jenkins can't access Docker

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

### Permission denied while running Docker commands

```bash
sudo chmod 666 /var/run/docker.sock
```

### Jenkins not starting

```bash
sudo systemctl status jenkins
sudo journalctl -u jenkins -f
```

### Port 8080 already in use

Edit Jenkins port:
```bash
sudo nano /etc/default/jenkins
# Change HTTP_PORT=8080 to HTTP_PORT=8081
sudo systemctl restart jenkins
```

## Verify Installation

After setup, verify:

1. Jenkins is running: `http://localhost:8080`
2. Docker is working: `docker ps`
3. Jenkins can access Docker: Check Build logs in Jenkins
4. Application is deployed: `curl http://localhost:3000`

## Quick Commands Reference

```bash
# Check Jenkins status
sudo systemctl status jenkins

# Restart Jenkins
sudo systemctl restart jenkins

# View Jenkins logs
sudo journalctl -u jenkins -f

# Check running containers
docker ps

# View app logs
docker logs hello-world-express

# Test the application
curl http://localhost:3000
curl http://localhost:3000/health
```
