# Next.js Hello World — DevOps Internship Assessment

This repository contains a basic **Next.js** "Hello World" app, containerized with Docker, a GitHub Actions workflow to build & push to **GitHub Container Registry (GHCR)**, and Kubernetes manifests to deploy to **Minikube**.

## Contents
- `pages/index.js` — simple Next.js page
- `Dockerfile` — multi-stage build for production
- `.github/workflows/ci.yml` — build & push workflow to GHCR (pushes on `main`)
- `k8s/deployment.yaml`, `k8s/service.yaml` — Kubernetes manifests for Minikube
- `README.md` — this file

## Quick local dev
1. Install dependencies:
   ```bash
   npm ci
   ```
2. Run dev server:
   ```bash
   npm run dev
   ```
   Open http://localhost:3000

## Build & run with Docker (local)
1. Build image:
   ```bash
   docker build -t nextjs-local:latest .
   ```
2. Run container:
   ```bash
   docker run -p 3000:3000 nextjs-local:latest
   ```
   Open http://localhost:3000

## GitHub Actions -> GHCR notes
The workflow in `.github/workflows/ci.yml` builds and pushes to GHCR on push to `main`.
It uses the automatic `GITHUB_TOKEN` with `packages: write` permission. The image name is:
- `ghcr.io/ellamlamurali/nextjs-app:latest` and `ghcr.io/ellamlamurali/nextjs-app:<sha>`

> **Note:** packages pushed to GHCR are only visible to the repo and organization by default.
To make the GHCR image public, after pushing navigate to **https://github.com/orgs/ellamlamurali/packages/container/package/nextjs-app** (or your GitHub Packages settings) and adjust visibility to public.

## Deploy to Minikube (recommended)
Example steps to run the app on Minikube:

1. Start minikube:
   ```bash
   minikube start
   ```
2. If you want to use the GHCR image directly (requires Minikube to be able to pull from GHCR):
   ```bash
   kubectl apply -f k8s/deployment.yaml
   kubectl apply -f k8s/service.yaml
   ```
   Then open:
   ```bash
   minikube service nextjs-service --url
   ```
3. Alternatively (recommended for offline/local development), load the locally built image into Minikube so you don't need GHCR:
   ```bash
   docker build -t ghcr.io/ellamlamurali/nextjs-app:latest .
   minikube image load ghcr.io/ellamlamurali/nextjs-app:latest
   kubectl apply -f k8s/deployment.yaml
   kubectl apply -f k8s/service.yaml
   minikube service nextjs-service --url
   ```

## Notes for submission
- Create a **public** GitHub repository and push the project files.
- Ensure `main` branch triggers the workflow and the image gets pushed to GHCR.
- Include the **Repository URL** and **GHCR image URL** when emailing submission as requested by the assessment:
  - Example repo URL: `https://github.com/ellamlamurali/nextjs-devops-assessment`
  - Example GHCR image: `ghcr.io/ellamlamurali/nextjs-app:latest`

## Troubleshooting
- If workflow fails to push, check repository permissions for GitHub Packages and that packages write permissions are allowed.
- For Minikube image pull issues, use `minikube image load` as shown above.

---
Good luck — you've got a minimal, complete submission for the DevOps assessment.
