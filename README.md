# Simple AWS App Runner Web App (Flask + Docker + GitHub Actions)

A minimal Flask app containerized with Docker and deployed to **AWS App Runner** via **GitHub Actions**.
Use this as a starter you can push to GitHub.

## What you get

- Python/Flask web app serving on `/`.
- `Dockerfile` to build a container.
- GitHub Actions workflow that:
  - Assumes an AWS IAM role via GitHub OIDC.
  - Builds & pushes the image to Amazon ECR.
  - Updates an existing AWS App Runner service to the new image.

## Prerequisites

- An AWS account with permissions to use ECR and App Runner.
- An **ECR repository** (e.g. `simple-aws-apprunner-app`) in your region.
- An **App Runner** service already created from an ECR image. (Create once, then CI/CD will update it.)

> Tip: When creating the App Runner service the first time, set **Port** to `8080`. Grant the service an **ECR access role** so it can pull your private image.

## Configure GitHub

1. Create a new GitHub repo and push this project.
2. Set up **GitHub OIDC** with AWS (recommended):
   - In AWS IAM, create a role that trusts GitHub's OIDC provider.
   - Allow the role to use ECR and App Runner (e.g. `AmazonEC2ContainerRegistryPowerUser`, `AWSAppRunnerFullAccess`, or a least-privilege custom policy).
   - Note the role ARN.
3. In your GitHub repo, set the following **Secrets** and **Variables**:
   - **Secrets**
     - `AWS_ROLE_TO_ASSUME` — the IAM Role ARN for GitHub OIDC.
     - `APP_RUNNER_SERVICE_ARN` — your App Runner Service ARN.
   - **Variables** (Repository → Settings → Variables → Actions)
     - `AWS_REGION` — e.g. `eu-west-1`.
     - `ECR_REPOSITORY` — e.g. `simple-aws-apprunner-app`.

The workflow uses these to authenticate, push the image, and trigger a deploy.

## Local dev (optional)

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python app/main.py
# http://localhost:8080
```

## Docker build & run (optional)

```bash
docker build -t simple-aws-apprunner-app:local .
docker run -p 8080:8080 simple-aws-apprunner-app:local
# http://localhost:8080
```

## Deploy flow

On push to `main`, GitHub Actions will:
1) Log in to ECR (creating the repository if needed),
2) Build and push the Docker image (tagged with the commit SHA and `latest`),
3) Update the App Runner service to use the new image.

If your App Runner service is configured for **auto-deploy from ECR**, you can remove the explicit `update-service` step in the workflow.

---

### Folder structure

```
.
├── .github/
│   └── workflows/
│       └── deploy.yml
├── app/
│   └── main.py
├── .dockerignore
├── .gitignore
├── Dockerfile
├── requirements.txt
└── README.md
```

Enjoy!
