# Wisecow Application – Docker, Kubernetes & CI/CD

## Project Overview

This project demonstrates containerization and deployment of the Wisecow application using Docker and Kubernetes.

It includes an automated CI/CD pipeline using GitHub Actions to build and push Docker images to Docker Hub and deploy the updated application to a Kubernetes cluster using a self-hosted GitHub Actions runner.

HTTPS communication is configured using Kubernetes Ingress and a TLS certificate.

## Technologies Used

- Linux (Ubuntu)
- Bash
- Docker
- Docker Hub
- Kubernetes
- Minikube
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

The application is packaged into a Docker image using the Dockerfile.

The container includes the required dependencies:
- Bash
- fortune-mod
- cowsay
- netcat-openbsd

Docker Hub image:

`parvathi2003/wisecow`

Build the image locally:

```bash
docker build -t wisecow:v2 .
```

Run the container:

```bash
docker run -d -p 4499:4499 --name wisecow wisecow:v2
```

Test the application:

```bash
curl http://localhost:4499
```

## Kubernetes Deployment

The application is deployed to Minikube using Kubernetes manifests.

Deployment configuration:
- Kubernetes namespace: `wisecow`
- Replicas: 2
- Container port: 4499
- Service type: NodePort
- NodePort: 30499

Apply the Kubernetes manifests:

```bash
kubectl apply -f kubernetes/
```

Check deployment:

```bash
kubectl get deployments -n wisecow
kubectl get pods -n wisecow
kubectl get services -n wisecow
```

## TLS Configuration

HTTPS is configured using:
- NGINX Ingress Controller
- Kubernetes TLS Secret
- Self-signed TLS certificate for local testing

The Ingress routes HTTPS traffic to the Wisecow Kubernetes Service.

The local TLS certificate and private key are not committed to this repository.

## CI/CD Pipeline

GitHub Actions automates the build and deployment process.

### Pipeline workflow

1. A code change is pushed to the `main` branch.
2. GitHub Actions builds the Docker image.
3. The image is pushed to Docker Hub with `latest` and Git commit SHA tags.
4. After a successful build, the self-hosted runner executes the deployment job.
5. Kubernetes updates the Wisecow Deployment to use the new image.
6. The pipeline checks the Kubernetes rollout status.

### GitHub Actions

Workflow file:

`.github/workflows/docker-build-push.yml`

The build job uses a GitHub-hosted runner, while the deployment job uses a self-hosted Linux runner connected to the local Minikube cluster.

Docker Hub credentials are stored securely using GitHub repository secrets.

## Verification

The deployment was verified successfully:

- Docker image build and push: Successful
- GitHub Actions CI/CD workflow: Successful
- Kubernetes deployment: 2/2 replicas available
- Both application pods: Running
- Pod restarts: 0
- HTTPS endpoint: Tested successfully

## Security Notes

- Docker Hub credentials are stored in GitHub Secrets.
- TLS private keys and certificates are excluded from Git using `.gitignore`.
- The self-hosted runner is used for trusted deployment workflows.
- The local self-signed TLS certificate is intended for demonstration and testing, not production use.

## Author

Parvathi S. Kallanagoudar

GitHub: https://github.com/ParvathiSKallanagoudar
