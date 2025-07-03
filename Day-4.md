**GIT**:
  Git is a distributed version control system used to track changes in source code during software development. It allows multiple developers to work on project simultaneously, manage code history,collaborate efficiently.

**GIT HUB**:
  GitHub is a cloud-based platform that hosts Git repositories and provides tools for collaboration,version control,and project management.It supports features like pull requests,issues,and GitHub actions for CI/CD.

**DOCKER**:
  Docker is a platform that enables developers to package applications into containers-lightweight,portable,and self-sufficient units that include everything needed to run the applications (code, runtime, libraries, etc..).

**VIRTUALIZATION**:
 Virtualization is the process of creating virtual instances of computing resources, such as operating system,servers,or storage, on a single physical hardware system using a hypervisor.

**CONTAINER**:
  A container is a lightweight, portable, and isolated environment that runs a piece of software and all its dependencies. Unlike virtual machines, containers share the host OS kernel, making then faster and more resources efficient.

**HYPERVISOR**
  A hypervisor (also called a Virtual Machine Monitor or VMM) is a software layer that enables the creation and management of Virtual Machines (VMs) by allocating physical resources to each VM.

**SPLINTER CODE**
name: Super-Linter

on: push

permissions: # Explicit permissions (recommended by Checkov)
  contents: read

jobs:
  super-lint:
    name: Lint code base
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Run Super-Linter
        uses: github/super-linter@v6
        env:
          DEFAULT_BRANCH: main
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

**OR**
 name: Super-Linter

on: push

permissions:
  contents: read

jobs:
  super-lint:
    name: Lint code base
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Run Super-Linter
        uses: github/super-linter@v6
        env:
          DEFAULT_BRANCH: main
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          VALIDATE_ALL_CODEBASE: true

**HTML CODE**
: <!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <title>Welcome</title>
  </head>
  <body>
    <h1>Welcome</h1>
  </body>
</html>











