# DAY 4 - Runners & Execution Environments in GitHub Actions ⚙️

## Overview

Today I learned about GitHub Actions Runners and Execution Environments, which are responsible for executing CI/CD workflows.
A runner is the machine that actually runs the jobs defined in a GitHub Actions workflow.
Understanding runners is important because they define where and how your CI/CD pipelines are executed.

---

# What is a Runner?

A Runner is a server (virtual machine or physical machine) that executes GitHub Actions workflows.

Whenever a workflow is triggered, GitHub assigns a runner to execute the jobs.

---

# Types of Runners

## 1. GitHub-Hosted Runners

These are runners provided and managed by GitHub.

### Features:
- Pre-configured environments
- No setup required
- Automatically managed
- Free for public repositories

### Example:
```yaml
runs-on: ubuntu-latest
```

### Supported OS:
- Ubuntu Linux
- Windows
- macOS

---

## 2. Self-Hosted Runners

These are custom machines configured by the user.

### Features:
- Full control over environment
- Custom software installation
- Used in enterprise environments
- Can be physical or cloud VM

### Use Cases:
- Private infrastructure
- Security-sensitive applications
- Custom dependency requirements

---

# How Runners Work

When a workflow is triggered:

1. GitHub receives event (push, PR, etc.)
2. GitHub selects a runner
3. Runner downloads workflow
4. Runner executes jobs step by step
5. Logs are sent back to GitHub

---

# Execution Environment

Each runner provides an isolated environment where jobs execute.

## What happens inside a runner:
- Fresh virtual machine is created (for GitHub-hosted)
- Required tools are pre-installed (Node, Python, Docker, etc.)
- Each job runs in isolation
- After execution, environment is destroyed

---

# Runner Label Example

```yaml id="runner_example"
jobs:
  build:
    runs-on: ubuntu-latest
```

---

# Common Runner Labels

| Runner | Description |
|--------|-------------|
| ubuntu-latest | Linux environment |
| windows-latest | Windows environment |
| macos-latest | macOS environment |

---

# Self-Hosted Runner Setup Flow

```text
Machine (VM / Server)
        ↓
Install GitHub Runner Package
        ↓
Connect to GitHub Repository
        ↓
Register Runner
        ↓
Execute Workflows
```

---

# Why Runners Are Important

Runners define:

- Where workflows execute
- Performance of CI/CD pipelines
- Available tools and dependencies
- Security boundaries

---

# GitHub-Hosted vs Self-Hosted Runners

| Feature | GitHub-Hosted | Self-Hosted |
|--------|--------------|-------------|
| Setup | Automatic | Manual |
| Maintenance | GitHub handles | User handles |
| Cost | Free (limited) | Infrastructure cost |
| Control | Low | Full control |
| Security | Standard | Custom security |

---

# Real-World Example

### CI Pipeline Execution

```text
Developer Push
      ↓
GitHub Actions Triggered
      ↓
Runner Assigned (ubuntu-latest)
      ↓
Code Checkout
      ↓
Install Dependencies
      ↓
Run Tests
      ↓
Build Application
```

---

# Example Workflow Using Runner

```yaml id="runner_workflow"
name: Runner Demo Pipeline

on:
  push:

jobs:
  demo:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Print System Info
        run: uname -a

      - name: Show Current Directory
        run: pwd
```

---

# Key Takeaways

- Runners are execution machines for workflows
- GitHub provides hosted runners by default
- Self-hosted runners provide full control
- Each job runs in an isolated environment
- Runner selection impacts CI/CD performance

---

# Day 4 Outcome

By the end of Day 4, I learned:

- What GitHub Actions runners are
- Types of runners (hosted vs self-hosted)
- How execution environments work
- How workflows are executed internally
- Importance of runner selection in DevOps pipelines

---

