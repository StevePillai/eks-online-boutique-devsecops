# DevSecOps: Securing and Deploying Online Boutique on AWS EKS

## Project Overview

This project focuses on improving the container security of the Online Boutique microservices application and deploying the updated frontend to Amazon EKS.

I used Trivy to scan the Docker image, upgraded vulnerable dependencies, rebuilt the image, pushed it to Amazon ECR, and deployed it to an EKS cluster.

## Technologies Used

- AWS EKS – Kubernetes orchestration
- AWS ECR – Container image registry
- Docker – Containerization
- Kubernetes – Application deployment
- Trivy – Vulnerability scanning
- Go – Frontend application
- Linux / WSL – Development environment

## Security Remediation

The original frontend image was scanned using Trivy.

**Before remediation:**
- Total findings: 91
- UNKNOWN: 2
- LOW: 5
- MEDIUM: 36
- HIGH: 48
- CRITICAL: 0

I upgraded application dependencies, including gRPC, OpenTelemetry and Go networking libraries. I also updated the frontend code to maintain compatibility with the newer OpenTelemetry API.

After upgrading the dependencies, I rebuilt and rescanned the Docker image.

**After remediation:**
- Total findings: 1
- UNKNOWN: 1
- LOW: 0
- MEDIUM: 0
- HIGH: 0
- CRITICAL: 0

This represents approximately 98.9% fewer vulnerability findings.

### Remaining Finding

The final scan reported GO-2026-5932 in `golang.org/x/crypto v0.58.0`, related to its OpenPGP package.

The application source does not directly use this package. However, the finding remains documented and requires further investigation.

## Deployment Workflow

1. Scanned the original Docker image using Trivy.
2. Investigated reported vulnerabilities.
3. Upgraded vulnerable dependencies.
4. Updated application code for compatibility.
5. Ran Go tests and build checks.
6. Built the updated Docker image.
7. Pushed the image to AWS ECR using a new immutable tag.
8. Updated the Kubernetes frontend manifest.
9. Applied the updated manifest to Amazon EKS.
10. Verified the deployment rollout and running image digest.
11. Tested the application using Kubernetes port forwarding.

## AWS
