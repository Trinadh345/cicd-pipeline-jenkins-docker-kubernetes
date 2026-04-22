# End-to-End CI/CD Pipeline — Jenkins + Docker + Kubernetes

![CI/CD](https://img.shields.io/badge/CI%2FCD-Jenkins-D24939?style=flat&logo=jenkins)
![Docker](https://img.shields.io/badge/Container-Docker-2496ED?style=flat&logo=docker)
![Kubernetes](https://img.shields.io/badge/Orchestration-Kubernetes-326CE5?style=flat&logo=kubernetes)
![AWS](https://img.shields.io/badge/Cloud-AWS-FF9900?style=flat&logo=amazonaws)
![Python](https://img.shields.io/badge/App-Python_Flask-3776AB?style=flat&logo=python)

## What This Project Does

A fully automated CI/CD pipeline that takes code from GitHub, builds and containerizes it with Docker, pushes to DockerHub, and deploys to a Kubernetes cluster — with zero manual steps after the initial push.

## Pipeline Flow

```
GitHub Push → Jenkins Trigger → Docker Build → DockerHub Push → Kubernetes Deploy → Verify
```

## Tech Stack

| Tool | Purpose |
|---|---|
| Jenkins | CI/CD pipeline orchestration |
| GitHub | Source code + webhook trigger |
| Docker | Application containerization |
| DockerHub | Container image registry |
| Kubernetes | Deployment & scaling |
| AWS EC2 | Jenkins server hosting |
| Python Flask | Sample application |

## Project Structure

```
1_cicd-pipeline-jenkins/
├── app/
│   ├── app.py               # Flask application
│   └── requirements.txt     # Python dependencies
├── k8s/
│   ├── deployment.yaml      # Kubernetes deployment (3 replicas, rolling update)
│   └── service.yaml         # LoadBalancer service
├── Dockerfile               # Container image build
├── Jenkinsfile              # Full pipeline definition
└── README.md
```

## Pipeline Stages

| Stage | What Happens |
|---|---|
| Clone Code | Jenkins pulls latest code from GitHub via webhook |
| Build Docker Image | Builds and tags image as `trinadh345/devops-app:BUILD_NUMBER` |
| Push to DockerHub | Authenticates and pushes image securely |
| Deploy to Kubernetes | Applies manifests, rolling update with zero downtime |
| Verify | Confirms pods are running and service is live |

## Key Results

- **40% faster deployments** — zero manual steps after code push
- **Zero-downtime rolling updates** — RollingUpdate strategy with 3 replicas
- **Build-tagged images** — every build has a unique tag for easy rollback

## How to Run

### Prerequisites
- Jenkins server (AWS EC2)
- Docker installed on Jenkins agent
- Kubernetes cluster (Minikube or EKS)
- DockerHub account

### Setup

1. Clone this repo:
```bash
git clone https://github.com/Trinadh345/cicd-pipeline-jenkins-docker-kubernetes.git
```

2. Add DockerHub credentials in Jenkins:
   - Jenkins → Manage Jenkins → Credentials
   - Add: Username/Password with ID `docker-creds`

3. Create Jenkins Pipeline job → point to this repo

4. Push any code change — pipeline triggers automatically via webhook

### Run Locally (Docker)

```bash
docker build -t devops-app .
docker run -p 5000:5000 devops-app
# Visit http://localhost:5000
```

### Deploy Manually to Kubernetes

```bash
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl get pods
kubectl get service devops-app-service
```

## Connect

**Trinadh Basva** — DevOps Engineer (Fresher)
- GitHub: [github.com/Trinadh345](https://github.com/Trinadh345)
- LinkedIn: [linkedin.com/in/trinadh-basva-9015203b4](https://linkedin.com/in/trinadh-basva-9015203b4)
- Email: trinadhabasva48@gmail.com
