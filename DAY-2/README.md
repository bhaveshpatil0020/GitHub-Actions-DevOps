# DAY 2 - YAML Fundamentals for GitHub Actions ⚙️

## Overview

Today I learned YAML (Yet Another Markup Language), which is the configuration language used to define GitHub Actions workflows.
GitHub Actions workflows are always written in YAML and stored inside:

```bash
.github/workflows/
```

Understanding YAML is essential for building CI/CD pipelines in DevOps because it is the foundation of automation in tools like GitHub Actions, Kubernetes, Docker Compose, and Ansible.

---

# What is YAML?

YAML is a human-readable data serialization language used for writing configuration files.

It is NOT a programming language. It is purely used to define structure, configuration, and automation logic.

---

# Why YAML is Important in DevOps

YAML is widely used because:

- Easy to read and write
- Minimal syntax complexity
- Human-friendly format
- Standard for infrastructure automation

### DevOps Tools Using YAML:
- GitHub Actions (CI/CD pipelines)
- Kubernetes (deployments, services, configs)
- Docker Compose (multi-container applications)
- Ansible (configuration management)

---

# YAML Syntax Rules

## 1. Key-Value Pairs

YAML represents data in key-value format.

```yaml
name: GitHub Actions Pipeline
```

---

## 2. Lists (Arrays)

Lists are created using `-`

```yaml id="yaml_list"
tools:
  - git
  - docker
  - kubernetes
```

---

## 3. Indentation is Critical

YAML is indentation-sensitive. Structure is defined using spaces.

✔ Correct:

```yaml id="yaml_correct"
jobs:
  build:
    runs-on: ubuntu-latest
```

❌ Incorrect:

```yaml id="yaml_wrong"
jobs:
build:
runs-on: ubuntu-latest
```

Even a small indentation mistake can break the entire workflow.

---

## 4. Comments

Comments are written using `#`

```yaml id="yaml_comment"
# This is a YAML comment
name: CI Pipeline
```

---

# GitHub Actions YAML Structure

A typical workflow structure:

```yaml id="gha_structure"
name: Workflow Name

on:
  push:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Run Command
        run: echo "Hello GitHub Actions"
```

---

# Explanation of Key Components

## 1. name
Defines the workflow name shown in GitHub Actions UI.

---

## 2. on
Defines the event that triggers the workflow.

Common triggers:
- push
- pull_request
- workflow_dispatch (manual trigger)
- schedule (cron jobs)

---

## 3. jobs
Represents a collection of tasks executed in the workflow.

Jobs can:
- Run independently
- Run in parallel
- Depend on other jobs

---

## 4. runs-on
Defines the execution environment (runner).

Common runners:
- ubuntu-latest
- windows-latest
- macos-latest

---

## 5. steps
Defines sequential tasks inside a job.

Each step can:
- Run shell commands
- Use prebuilt GitHub Actions

---

# Important GitHub Actions Keywords

| Keyword | Meaning |
|--------|--------|
| name | Workflow name |
| on | Trigger event |
| jobs | Collection of jobs |
| runs-on | Execution environment |
| steps | Sequence of tasks |
| uses | Prebuilt GitHub Action |
| run | Execute command |

---

# Common Trigger Events

```yaml id="yaml_triggers"
on:
  push:
```

Other triggers:
- pull_request → Runs on PR creation
- workflow_dispatch → Manual trigger
- schedule → Time-based execution

---

# Example GitHub Actions Workflow

```yaml id="yaml_example"
name: Simple CI Pipeline

on:
  push:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Run Command
        run: echo "YAML is working in GitHub Actions"
```

---

# YAML vs Programming Language

| YAML | Programming Language |
|------|---------------------|
| Configuration format | Logic implementation |
| No loops or conditions | Full programming capability |
| Structure-based | Function-based |
| Used in DevOps tools | Used in application development |

---

# Common Mistakes in YAML

- Incorrect indentation
- Missing space after `:`
- Mixing tabs and spaces
- Wrong nesting structure

---

# Real-World Usage in DevOps

YAML is widely used in:

- CI/CD pipelines (GitHub Actions)
- Kubernetes deployments
- Docker Compose setups
- Infrastructure automation (Ansible)

---

# Key Takeaways

- YAML is a configuration language used in DevOps
- It is indentation-sensitive
- It uses key-value structure
- Lists are created using hyphens (-)
- It is the foundation of GitHub Actions workflows
- It is widely used across modern DevOps tools

---

# Day 2 Outcome

By the end of Day 2, I learned:

- YAML syntax and structure
- Indentation rules and importance
- GitHub Actions workflow format
- Core configuration concepts used in DevOps
- Real-world usage of YAML in automation tools

---

