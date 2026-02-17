🚀 Full Stack CI/CD Deployment using GitHub Actions + AWS ECR + EC2 + Docker Compose
This project demonstrates an end-to-end CI/CD pipeline where Docker images for a multi-container full-stack application are automatically built, pushed to Amazon ECR, and deployed on an EC2 instance using Docker Compose.

📌 Project Overview
This application contains three services:

Frontend (React)
Backend (Node.js API)
Database (MySQL)
The CI/CD pipeline performs:

✅ Docker image build
✅ Push images to Amazon ECR
✅ SSH into EC2 instance
✅ Pull latest images from ECR
✅ Deploy containers using Docker Compose

🏗 Architecture Flow
Developer Push Code to GitHub | v GitHub Actions Workflow Triggered | v Build Docker Images (Frontend + Backend + MySQL) | v Push Images to Amazon ECR | v SSH into EC2 Server | v EC2 Pulls Latest Images from ECR | v Docker Compose Deploys Containers

yaml Copy code

🛠 Tech Stack Used
GitHub Actions (CI/CD Automation)
Docker & Docker Compose
Amazon ECR (Container Registry)
AWS EC2 (Deployment Server)
Node.js + React + MySQL
📂 Project Structure
. ├── client/ # Frontend ├── backend/ # Backend API ├── mysql/ # MySQL Dockerfile + init script ├── docker-compose.yaml # Multi-container setup └── .github/workflows/ └── deploy.yml # CI/CD Pipeline

yaml Copy code

✅ Step-by-Step Setup Guide
1️⃣ Create ECR Repositories
Create 3 repositories in Amazon ECR:

backend-app
frontend-app
mysql-db
Example Registry URI:

117601052645.dkr.ecr.ap-south-1.amazonaws.com

yaml Copy code

2️⃣ Setup EC2 Instance
Launch an Amazon Linux EC2 instance and install Docker:

sudo yum update -y
sudo yum install docker -y
sudo service docker start
sudo usermod -aG docker ec2-user
newgrp docker
Install Docker Compose:

bash
Copy code
sudo curl -L "https://github.com/docker/compose/releases/download/v2.24.0/docker-compose-linux-x86_64" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
docker-compose version
3️⃣ Create App Directory on EC2
bash
Copy code
mkdir -p /home/ec2-user/app
cd /home/ec2-user/app
Place your docker-compose.yaml file here.

4️⃣ Generate SSH Key for GitHub Actions
On EC2:

bash
Copy code
ssh-keygen -t rsa -b 4096 -f /home/ec2-user/github-actions-key -N ""
Add public key:

bash
Copy code
cat /home/ec2-user/github-actions-key.pub >> /home/ec2-user/.ssh/authorized_keys
chmod 600 /home/ec2-user/.ssh/authorized_keys
Copy private key:

bash
Copy code
cat /home/ec2-user/github-actions-key
5️⃣ Add GitHub Secrets
Go to:

sql
Copy code
Repo → Settings → Secrets → Actions → New Secret
Add these secrets:

Secret Name	Value
AWS_ACCESS_KEY_ID	IAM Access Key
AWS_SECRET_ACCESS_KEY	IAM Secret Key
ECR_REGISTRY	117601052645.dkr.ecr.ap-south-1.amazonaws.com
EC2_HOST	EC2 Public IP
EC2_KEY	Private SSH Key Content

6️⃣ GitHub Actions Workflow File
File Path:

bash
Copy code
.github/workflows/deploy.yml
Pipeline performs:

Build Docker images

Push to ECR

SSH into EC2

Login to ECR

Pull latest images

Run Docker Compose

7️⃣ Docker Compose File Setup
Ensure your docker-compose.yaml uses ECR images:

yaml
Copy code
services:
  backend:
    image: <ECR_REGISTRY>/backend-app:latest

  frontend:
    image: <ECR_REGISTRY>/frontend-app:latest

  mysql:
    image: <ECR_REGISTRY>/mysql-db:latest
8️⃣ Deployment Trigger
Once everything is ready, just push code:

bash
Copy code
git add .
git commit -m "Deploy pipeline working"
git push origin main
GitHub Actions will automatically deploy your app 🚀

✅ Output Verification
On EC2, check running containers:

bash
Copy code
docker ps
Check logs:

bash
Copy code
docker logs backend-app
🎉 Result
With every push to GitHub:

✅ Images build automatically
✅ Push to ECR
✅ EC2 pulls latest version
✅ Application redeploys using Docker Compose
