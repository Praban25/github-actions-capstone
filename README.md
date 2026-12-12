# github-actions-capstone

# GitHub Actions Capstone Project

[![PR Pipeline](https://github.com/Praban25/github-actions-capstone/actions/workflows/pr-pipeline.yml/badge.svg)](https://github.com/Praban25/github-actions-capstone/actions/workflows/pr-pipeline.yml)
[![Main Branch Pipeline](https://github.com/Praban25/github-actions-capstone/actions/workflows/main-pipeline.yml/badge.svg)](https://github.com/Praban25/github-actions-capstone/actions/workflows/main-pipeline.yml)
[![Scheduled Health Check](https://github.com/Praban25/github-actions-capstone/actions/workflows/health-check.yml/badge.svg)](https://github.com/Praban25/github-actions-capstone/actions/workflows/health-check.yml)

Day 48 – GitHub Actions Project: End-to-End CI/CD Pipeline

# GitHub Actions Capstone Project

A simple Python Flask application containerized with Docker, designed for practicing CI/CD pipelines with GitHub Actions.

## Endpoints
- `/`: Welcome message
- `/health`: Returns application health status

## Local Quickstart
1. Install dependencies:
   ```bash
   pip install -r requirements.txt



# Pipeline Architecture Diagram

flowchart LR
    subgraph PR["1. Pull Request Flow"]
        A[PR Opened / Updated] --> B[reusable-build-test.yml]
        B --> C[PR Checks Pass & Summary]
    end

    subgraph MAIN["2. Main Branch Release Flow"]
        D[Merge / Push to main] --> E[reusable-build-test.yml]
        E --> F[reusable-docker.yml<br/>Push :latest & :sha-hash]
        F --> G[Deploy to production<br/>Manual Approval Gate]
    end

    subgraph CRON["3. Scheduled Monitoring Flow"]
        H[Every 12 Hours / Manual] --> I[Pull :latest & Run Container]
        I --> J[Curl /health & Write Step Summary]
    end


# Summary:
* PR Flow (pr-pipeline.yml): PR opened or updated -> calls reusable-build-test.yml (starts Flask in background, runs test_app.py) -> runs pr-comment summary without building or pushing any Docker image.

* Main Release Flow (main-pipeline.yml): Merge/push to main -> computes 7-character short commit SHA -> calls reusable-build-test.yml -> calls reusable-docker.yml twice to push :latest and :sha-<hash> to Docker Hub -> pauses for production environment approval before running deploy.

* Scheduled Monitoring (health-check.yml): Triggers every 12 hours (0 */12 * * *) or manually via workflow_dispatch -> pulls prabankini2026udaan/github-actions-capstone:latest -> runs container -> curls /health -> stops/removes container (if: always()) -> writes Markdown report to $GITHUB_STEP_SUMMARY.
