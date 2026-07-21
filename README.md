<div align="center">

# 🚀 SyncPad

### A full-stack application containerized with Docker and deployed on AWS ECS using ECR.

</div>

---

## 📌 About The Project

**SyncPad** is a full-stack web application built with a separate frontend and backend architecture, containerized using Docker, and deployed on AWS cloud infrastructure.

The project uses a **multi-stage Docker build** to optimize the final container image:

- 🎨 The frontend is built separately using a Node.js build stage.
- 📦 The generated frontend `dist` files are copied into the backend container.
- 🖥️ The backend serves the frontend as static files.
- 🗄️ The final Docker image is stored in **AWS Elastic Container Registry (ECR)**.
- ☁️ The application runs as a containerized service using **AWS Elastic Container Service (ECS)**.

This setup provides a production-ready deployment workflow from local development → Docker → AWS cloud.

---

## 🛠️ Tech Stack

**Frontend**
- JavaScript / React (or your frontend framework)
- npm
- HTML/CSS

**Backend**
- Node.js
- Express.js

**DevOps & Cloud**
- Docker
- Docker Multi-stage Builds
- AWS Elastic Container Registry (ECR)
- AWS Elastic Container Service (ECS)

---

## 📂 Project Structure

```
SyncPad/
│
├── Frontend/
│   ├── src/
│   ├── package.json
│   └── ...
│
├── Backend/
│   ├── server.js
│   ├── package.json
│   └── ...
│
├── Dockerfile
├── .dockerignore
├── .gitignore
├── LICENSE
│
└── .vscode/
    └── settings.json
```

---

## 🐳 Docker Architecture

This project uses a **multi-stage Docker build**.

### 🔹 Stage 1: Frontend Builder

Base image:

```
node:20-alpine
```

Steps:

```dockerfile
COPY Frontend/
npm install
npm run build
```

This generates:

```
Frontend/dist
```

---

### 🔹 Stage 2: Backend Production Image

Base image:

```
node:20-alpine
```

Steps:

```dockerfile
COPY Backend/
npm install
```

Then the frontend build output is copied:

```
Frontend/dist
        |
        ↓
/app/public
```

The backend serves the frontend from the `public` directory.

Container startup:

```bash
node server.js
```

---

## ✅ Prerequisites

Before running this project, make sure you have:

- ✔️ Node.js installed
- ✔️ npm installed
- ✔️ Docker installed
- ✔️ AWS CLI configured
- ✔️ AWS Account with:
  - ECR permissions
  - ECS permissions

Check installations:

```bash
node -v
npm -v
docker --version
aws --version
```

---

## 💻 Local Development Setup

### 1️⃣ Clone Repository

```bash
git clone <repository-url>

cd SyncPad
```

---

### 2️⃣ Setup Frontend

Navigate to frontend:

```bash
cd Frontend
```

Install dependencies:

```bash
npm install
```

Run frontend:

```bash
npm run dev
```

---

### 3️⃣ Setup Backend

Open another terminal:

```bash
cd Backend
```

Install dependencies:

```bash
npm install
```

Create environment file:

```
.env
```

Add required variables:

```env
PORT=3000
DATABASE_URL=<your_database_url>
OTHER_VARIABLES=<values>
```

Start backend:

```bash
node server.js
```

or:

```bash
npm run dev
```

---

## 🐳 Docker Build & Run

### 🔨 Build Docker Image

From the project root:

```bash
docker build -t syncpad .
```

---

### ▶️ Run Container

```bash
docker run -p 3000:3000 syncpad
```

Application will be available at:

```
http://localhost:3000
```

---

### 📋 Check Running Containers

```bash
docker ps
```

Stop container:

```bash
docker stop <container-id>
```

---

## ☁️ AWS Deployment (ECR + ECS)

### 1️⃣ Create ECR Repository

Create an AWS ECR repository to store the Docker image.

Example:

```
syncpad
```

---

### 2️⃣ Authenticate Docker with ECR

```bash
aws ecr get-login-password --region <region> \
| docker login \
--username AWS \
--password-stdin <aws_account_id>.dkr.ecr.<region>.amazonaws.com
```

---

### 3️⃣ Tag Docker Image

```bash
docker tag syncpad:latest \
<aws_account_id>.dkr.ecr.<region>.amazonaws.com/syncpad:latest
```

---

### 4️⃣ Push Image to ECR

```bash
docker push \
<aws_account_id>.dkr.ecr.<region>.amazonaws.com/syncpad:latest
```

---

### 5️⃣ Deploy on ECS

High-level deployment flow:

```
Docker Image
      |
      ↓
AWS ECR Repository
      |
      ↓
ECS Task Definition
      |
      ↓
ECS Service
      |
      ↓
Running Container
```

Steps:

1. Create ECS Cluster
2. Create Task Definition
3. Configure container image from ECR
4. Configure ports and environment variables
5. Create ECS Service
6. Monitor running tasks

---

## 🔐 Environment Variables

Environment files are required for running the application.

Example:

```
.env
```

The `.env` file is intentionally excluded from version control:

```
.gitignore
.dockerignore
```

> ⚠️ **Never commit sensitive information such as:**
> - Database credentials
> - API keys
> - AWS secrets
> - JWT secrets

---

## 🚀 Future Improvements

- ⚙️ Add CI/CD pipeline using GitHub Actions
- 🌐 Add AWS Application Load Balancer
- 🔒 Add HTTPS using AWS Certificate Manager
- 📈 Implement auto-scaling with ECS
- 📊 Add monitoring using CloudWatch
- 🏷️ Add automated Docker image versioning

---

## 📜 License

This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.

You are free to use, modify, and distribute this project.

---

<div align="center">

### ⭐ If you found this project useful, consider giving it a star!

</div>
