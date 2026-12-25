# Wisecow Application – Docker, Kubernetes & CI/CD

## Project Overview

This project demonstrates the containerization and deployment of the Wisecow application using Docker and Kubernetes.

It implements an automated CI/CD pipeline using GitHub Actions to build and push Docker images to Docker Hub and deploy updated images to a local Kubernetes cluster using a self-hosted GitHub Actions runner.

HTTPS communication is configured using Kubernetes Ingress, NGINX, and a TLS certificate.

## Technologies Used

- Linux (Ubuntu)
- Bash
- Docker and Docker Hub
- Kubernetes and Minikube
- GitHub Actions
- NGINX Ingress Controller
- TLS/HTTPS

## Project Structure

```text
wisecow/
├── Dockerfile
├── wisecow.sh
├── .gitignore
├── README.md
├── kubernetes/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── ingress.yaml
└── .github/
    └── workflows/
        └── docker-build-push.yml
```

## Docker Containerization

The application is packaged into a Docker image with the required dependencies:

- Bash
- fortune-mod
- cowsay
- netcat-openbsd

**Docker Hub:** https://hub.docker.com/r/parvathi2003/wisecow

Build and run locally:

```bash
docker build -t wisecow:v2 .
docker run -d -p 4499:4499 --name wisecow wisecow:v2
curl http://localhost:4499
```

## Kubernetes Deployment

The application is deployed to Minikube using Kubernetes manifests.

| Configuration | Value |
|---|---|
| Namespace | `wisecow` |
| Replicas | 2 |
| Container port | 4499 |
| Service type | NodePort |
| NodePort | 30499 |

Deploy the application:

```bash
kubectl apply -f kubernetes/
```

Verify:

```bash
kubectl get deployments -n wisecow
kubectl get pods -n wisecow
kubectl get services -n wisecow
kubectl get ingress -n wisecow
```

## TLS/HTTPS Configuration

HTTPS is configured using:

- NGINX Ingress Controller
- Kubernetes TLS Secret
- Self-signed TLS certificate for local testing

The Ingress routes HTTPS traffic to the Wisecow Kubernetes Service.

The certificate and private key are excluded from Git and are not committed to the repository.

For local testing, the certificate can be verified using:

```bash
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8443:443
```

In another terminal:

```bash
curl --resolve wisecow.local:8443:127.0.0.1 \
  --cacert ~/wisecow/tls/wisecow.crt \
  https://wisecow.local:8443
```

This verifies HTTPS using the locally generated certificate.

## CI/CD Pipeline

GitHub Actions automates the image build, publishing, and deployment process.

### Pipeline Steps

1. A code change is pushed to the `main` branch.
2. GitHub Actions builds the Docker image.
3. The image is pushed to Docker Hub using `latest` and Git commit SHA tags.
4. After a successful build, the self-hosted runner executes the deployment job.
5. Kubernetes updates the Wisecow Deployment with the new image.
6. The pipeline verifies the Kubernetes rollout status.

**Workflow file:** `.github/workflows/docker-build-push.yml`

- Build job: GitHub-hosted runner.
- Deployment job: Self-hosted Linux runner connected to Minikube.
- Docker Hub credentials: Stored securely in GitHub repository secrets.

**Note:** The self-hosted runner and local Minikube cluster must be running for automatic deployment.

## Verification Results

- Docker image build and push: Successful
- GitHub Actions CI/CD workflow: Successful
- Kubernetes deployment: 2/2 replicas available
- Application pods: 2 Running
- Pod restarts: 0
- HTTPS endpoint: Tested successfully

## Security Notes

- Docker Hub credentials are stored in GitHub Secrets.
- TLS private keys and certificates are excluded using `.gitignore`.
- Deployment runs through a self-hosted runner for the trusted `main` branch workflow.
- The self-signed TLS certificate is intended for local demonstration, not production use.

## Author

**Parvathi S. Kallanagoudar**

GitHub: https://github.com/ParvathiSKallanagoudar

Project Repository: https://github.com/ParvathiSKallanagoudar/wisecow-devops-assignment

Docker Hub: https://hub.docker.com/r/parvathi2003/wisecow
