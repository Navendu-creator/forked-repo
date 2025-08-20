Hi I am Navendu kumar an AWS DevOps Engineer with 2 years of expreince

# Enterprise Project

## Problem Statement Overview
The assignment focuses on simulating **enterprise Git workflows** and collaboration scenarios.  
It involves:
- Setting up Git repositories
- Forking and cloning projects
- Branching strategies (GitFlow)
- Feature development and Pull Requests
- Handling merge conflicts
- Release creation, tagging, and hotfixes
- Stashing changes and cherry-picking commits

The goal is to understand **how teams collaborate in real-world development environments**.

---

## Solution Approach
1. **Repository Setup**
   - Initialize Git repository
   - Add README.md
   - First commit and push to remote

2. **Fork & Clone Workflow**
   - Fork original project on GitHub
   - Clone forked repo locally
   - Set upstream remote for future sync

3. **Branching Strategy**
   - Create `develop` branch from `main`
   - Create feature branches from `develop`
   - Implement features or bug fixes
   - Merge back to `develop` and handle conflicts

4. **Hotfixes & Releases**
   - Create `hotfix` branches from `main`
   - Fix critical bugs
   - Merge back to `main` and `develop`
   - Tag releases (v1.0, etc.)

5. **Advanced Git Operations**
   - Stash uncommitted changes before switching branches
   - Cherry-pick commits across branches if required

---

## Dependencies / Setup Instructions

### Prerequisites
- Git installed on your system (https://git-scm.com/)
- GitHub account
- Optional: Visual Studio Code or any code editor

### Setup Steps
1. Clone forked repo:
```bash
git clone https://gitrepo url
cd <forked-repo>
