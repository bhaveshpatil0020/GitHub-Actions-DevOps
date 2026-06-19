# DAY 3 - Workflows, Jobs & Steps in GitHub Actions ⚙️

## Overview

Today I learned the core execution structure of GitHub Actions: Workflows, Jobs, and Steps.
These three components define how a CI/CD pipeline is executed inside GitHub Actions.
Understanding this structure is essential for building real-world DevOps pipelines.

---

# GitHub Actions Execution Hierarchy

```text
Workflow
   └── Jobs
         └── Steps
```

---

# What is a Workflow?

A Workflow is a complete automation pipeline that defines when and how CI/CD tasks should run.

It is triggered by events such as:
- push
- pull_request
- workflow_dispatch (manual trigger)

### Workflow Location:
```bash
.github/workflows/
```

---

# What is a Job?

A Job is a set of steps that run in a single execution environment (runner).

### Key Features of Jobs:
- Runs independently by default
- Executes on a virtual machine (runner)
- Can run in parallel with other jobs
- Can depend on other jobs using `needs`

---

# Example of Multiple Jobs

```yaml id="jobs_example"
jobs:
  build:
    runs-on: ubuntu-latest

  test:
    runs-on: ubuntu-latest
```

---

# Job Dependency (needs)

Jobs can depend on each other using `needs`.

```yaml id="job_dependency"
jobs:
  build:
    runs-on: ubuntu-latest

  test:
    needs: build
    runs-on: ubuntu-latest
```

This ensures:
- `build` runs first
- `test` runs only after successful build

---

# What is a Step?

A Step is an individual task inside a job.

Steps are executed sequentially inside the same job.

Each step can:
- Run shell commands
- Use prebuilt GitHub Actions

---

# Example Steps

```yaml id="steps_example"
steps:
  - name: Checkout Code
    uses: actions/checkout@v4

  - name: Run Script
    run: echo "Hello GitHub Actions"
```

---

# Execution Flow

```text
Code Push
   ↓
Workflow Triggered
   ↓
Jobs Start
   ↓
Steps Execute Sequentially
   ↓
Runner Executes Commands
```

---

# Jobs vs Steps Difference

| Jobs | Steps |
|------|------|
| Run in separate environments | Run inside same job |
| Can run in parallel | Always sequential |
| Can have dependencies | No dependencies |
| Uses separate runners | Shares same runner |

---

# Parallel vs Sequential Execution

## Parallel Jobs
Jobs run at the same time by default.

```yaml id="parallel_jobs"
jobs:
  build:
    runs-on: ubuntu-latest

  test:
    runs-on: ubuntu-latest
```

---

## Sequential Jobs
Jobs run one after another using `needs`.

```yaml id="sequential_jobs"
jobs:
  build:
    runs-on: ubuntu-latest

  test:
    needs: build
    runs-on: ubuntu-latest
```

---

# Real-World DevOps Pipeline Example

```text
Developer Push
      ↓
Build Job
      ↓
Test Job
      ↓
Deploy Job
      ↓
Production Release
```

---

# Example Full Workflow

```yaml id="full_workflow"
name: CI Pipeline

on:
  push:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Build Step
        run: echo "Building Application"

  test:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Run Tests
        run: echo "Running Tests"
```

---

# Important Concepts

## 1. Workflow
Entire automation pipeline.

## 2. Job
Group of steps executed in a runner.

## 3. Step
Individual task inside a job.

---

# Why This Structure Matters

This structure allows:
- Modular pipelines
- Parallel execution for efficiency
- Controlled deployment flow
- Scalable CI/CD systems

---

# Key Takeaways

- Workflow = entire pipeline
- Jobs = independent execution units
- Steps = sequential tasks inside a job
- Jobs can run in parallel or sequentially
- Steps always run sequentially
- `needs` controls job dependencies

---

# Day 3 Outcome

By the end of Day 3, I learned:

- GitHub Actions execution hierarchy
- Difference between workflows, jobs, and steps
- Parallel vs sequential execution
- Job dependency management
- Real CI/CD pipeline structure

---


