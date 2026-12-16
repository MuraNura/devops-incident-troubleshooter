
# DevOps Incident Troubleshooter

An AI skill that helps DevOps engineers investigate infrastructure incidents, troubleshoot deployment failures, and identify root causes across AWS, Kubernetes, Terraform, and CI/CD pipelines.

## What It Does

The DevOps Incident Troubleshooter follows a structured investigation process to help engineers:

- Diagnose Kubernetes pod failures.
- Investigate AWS EKS infrastructure issues.
- Troubleshoot Terraform errors.
- Analyze Docker and container problems.
- Investigate Jenkins and GitHub Actions pipeline failures.
- Recommend safe remediation and validation steps.

## How It Works

The skill follows six stages:

1. Understand the incident and gather relevant information.
2. Analyze symptoms, logs, and error messages.
3. Perform safe diagnostic checks.
4. Identify and rank potential root causes.
5. Recommend remediation steps.
6. Verify the resolution and suggest prevention measures.

## Example

### Input

A Kubernetes engineer reports:

"My application pod in the production namespace is stuck in CrashLoopBackOff. The deployment was working yesterday. How can I troubleshoot it?"

### Expected Output

**1. Incident Summary**

The application pod is repeatedly crashing and Kubernetes is restarting it.

**2. Possible Root Causes**

- Application startup failure.
- Missing environment variables or secrets.
- Incorrect container configuration.
- Failed dependency connection.
- Insufficient memory or CPU.

**3. Investigation Steps**

Check pod status:

```bash
kubectl get pods -n production
```

Inspect pod events:

```bash
kubectl describe pod <pod-name> -n production
```

Review previous container logs:

```bash
kubectl logs <pod-name> -n production --previous
```

**4. Recommended Solution**

Analyze the container logs and pod events to identify the actual failure.

For example, if the logs show a missing environment variable, verify the deployment configuration and associated Kubernetes Secret.

Do not restart or modify production resources until the cause is understood and remediation is approved.

**5. Validation**

```bash
kubectl get pods -n production
kubectl get deployment -n production
```

Confirm that the pod is running and the deployment is healthy.

**6. Prevention**

- Add application health checks.
- Validate environment variables before deployment.
- Improve application logging.
- Add monitoring and alerting.

## Technologies

- AWS and Amazon EKS
- Kubernetes and Helm
- Terraform and Terragrunt
- Docker
- Jenkins and GitHub Actions
- Azure and Google Cloud Platform
- Prometheus and Grafana

## Installation

### Claude Code

Place the skill folder inside:

```text
.claude/skills/devops-incident-troubleshooter/SKILL.md
```

### Codex

Place the skill folder inside:

```text
.agents/skills/devops-incident-troubleshooter/SKILL.md
```

### GitHub Copilot

Use the skill in a compatible agent skills configuration by placing the folder in the supported skills directory.

### ChatGPT

Paste the contents of `SKILL.md` into a fresh chat and ask ChatGPT to follow the instructions.

## Project Structure

```text
devops-incident-troubleshooter/
├── SKILL.md
└── README.md
```

## Author

Created as a practical AI agent skill project demonstrating structured DevOps incident investigation and troubleshooting.
