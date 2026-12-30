# secure-hello-world-pipeline
Building The Tech Career in Devops an Cloud Security.

**Status: In progress.**  This README describes the plan. The pipeline is not built yet.


# secure-hello-world-pipeline

A secure CI/CD pipeline that scans, containerizes, and deploys a Flask app to AWS with Terraform, blocking leaked secrets, insecure infrastructure, and vulnerable images.

## Goal

Add security checks to every stage, so that unsafe changes are stopped before deployment.

## Planned pipeline

1. Push code to GitHub
2. Scan for leaked secrets
3. Scan the Terraform code for insecure settings
4. Build the Flask app into a Docker image
5. Scan the image for vulnerabilities
6. Deploy to AWS with Terraform, only if all checks pass

## Proposed tools

| Purpose | Tool |
|---|---|
| Application | Flask (Python) |
| CI/CD | GitHub Actions |
| Secret scanning | Gitleaks |
| Infrastructure scanning | Checkov |
| Containerization | Docker |
| Image scanning | Trivy |
| Infrastructure as code | Terraform |
| Cloud | AWS |

## Roadmap

- [ ] Create the Flask "Hello World" app
- [ ] Add a Dockerfile
- [ ] Add secret scanning
- [ ] Write the Terraform configuration
- [ ] Add infrastructure scanning
- [ ] Add image scanning
- [ ] Deploy to AWS
- [ ] Test that each check blocks an unsafe change
