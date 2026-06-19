# DAY 1 - Introduction to GitHub Actions 🚀

## Overview

Today I started learning GitHub Actions, a powerful CI/CD automation tool integrated into GitHub.
GitHub Actions allows developers to automate workflows like building, testing, and deploying applications directly from a GitHub repository.
This removes manual work and ensures consistent software delivery across environments.

---

## What is CI/CD?

CI/CD stands for:

### CI (Continuous Integration)
Continuous Integration is the practice of automatically:
- Merging code changes frequently
- Running automated tests
- Detecting errors early

### CD (Continuous Delivery / Deployment)
Continuous Delivery/Deployment is the practice of:
- Automatically preparing code for release
- Deploying applications to staging or production environments

---

## Why CI/CD is Important

Without CI/CD:
- Manual deployment process
- Human errors in production
- Environment mismatch issues
- Slow release cycles

With CI/CD:
- Faster development and delivery
- Automated testing
- Reliable deployments
- Consistent environments across dev, test, and production

---

## What is GitHub Actions?

GitHub Actions is a CI/CD automation platform provided by GitHub that allows you to:

- Build applications
- Run tests automatically
- Deploy applications
- Automate repetitive tasks
- Create DevOps workflows

It works directly inside your GitHub repository.

---

## Key Components of GitHub Actions

### 1. Workflows
A workflow is an automated process defined in a YAML file.

Location:
.github/workflows/

---

### 2. Events
Events trigger workflows.

Common events:
- push → Runs workflow when code is pushed
- pull_request → Runs workflow when a PR is created
- workflow_dispatch → Manual trigger

---

### 3. Jobs
A job is a set of steps that run in a virtual environment.

- Jobs can run in parallel
- Jobs can depend on each other

---

### 4. Steps
Steps are individual tasks inside a job.

Examples:
- Checkout code
- Run scripts
- Install dependencies

---

### 5. Runners
A runner is a virtual machine that executes workflows.

Example:
- ubuntu-latest
- windows-latest

---

## First GitHub Actions Workflow

A simple workflow example:

```yaml
name: CI Pipeline

on:
  push:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Run a command
        run: echo "Hello GitHub Actions"