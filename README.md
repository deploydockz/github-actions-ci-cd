# GitHub Actions CI/CD Pipeline

A complete CI/CD pipeline using GitHub Actions — build, test, Docker image push to Docker Hub, and rolling deploy to Kubernetes.

---

## Pipeline Flow

```
Push to main
     │
     ▼
┌─────────────┐
│    Build    │  Install deps, compile
└──────┬──────┘
       │
       ▼
┌─────────────┐
│    Test     │  Unit tests, lint
└──────┬──────┘
       │
       ▼
┌─────────────────────┐
│  Docker Build+Push  │  Build image, push to Docker Hub
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Deploy to K8s      │  kubectl rollout → Kubernetes
└─────────────────────┘
```

## Tools Used

- **GitHub Actions** — CI/CD orchestration
- **Docker** — containerization
- **Docker Hub** — image registry
- **Kubernetes** — deployment target
- **kubectl** — cluster interaction

## Project Structure

```
github-actions-ci-cd/
├── .github/
│   └── workflows/
│       ├── ci-cd.yml         # Main pipeline
│       └── pr-check.yml      # PR validation
├── app/
│   ├── app.py
│   ├── requirements.txt
│   └── tests/
│       └── test_app.py
├── Dockerfile
├── docker-compose.yml
└── k8s/
    ├── deployment.yaml
    └── service.yaml
```

## Prerequisites

- GitHub repository with Actions enabled
- Docker Hub account
- Kubernetes cluster with kubeconfig

## GitHub Secrets Required

| Secret | Description |
|---|---|
| `DOCKER_USERNAME` | Docker Hub username |
| `DOCKER_PASSWORD` | Docker Hub password/token |
| `KUBECONFIG` | Base64-encoded kubeconfig |

## Pipeline: ci-cd.yml

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  IMAGE_NAME: deploydockz/myapp

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      - name: Install dependencies
        run: pip install -r app/requirements.txt
      - name: Run tests
        run: pytest app/tests/

  build-and-push:
    needs: test
    runs-on: ubuntu-latest
    outputs:
      image_tag: ${{ steps.meta.outputs.version }}
    steps:
      - uses: actions/checkout@v4
      - name: Log in to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}
      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.IMAGE_NAME }}
          tags: |
            type=sha,prefix=
            type=raw,value=latest
      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          push: true
          tags: ${{ steps.meta.outputs.tags }}

  deploy:
    needs: build-and-push
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4
      - name: Set up kubectl
        uses: azure/setup-kubectl@v3
      - name: Configure kubeconfig
        run: |
          echo "${{ secrets.KUBECONFIG }}" | base64 -d > kubeconfig
          export KUBECONFIG=kubeconfig
      - name: Deploy to Kubernetes
        run: |
          kubectl set image deployment/myapp \
            myapp=${{ env.IMAGE_NAME }}:${{ needs.build-and-push.outputs.image_tag }}
          kubectl rollout status deployment/myapp
```

## Expected Output

```
✅ test         — All tests passed
✅ build-push   — Image pushed: deploydockz/myapp:abc1234
✅ deploy       — Rollout complete: deployment/myapp
```

## Future Improvements

- Add Slack/email notifications on failure
- Add staging environment before production
- Add image vulnerability scanning with Trivy
- Add semantic versioning tags
