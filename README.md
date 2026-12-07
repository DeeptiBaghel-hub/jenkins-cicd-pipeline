# Experiment 2: Building a CI/CD Automation Pipeline with Jenkins Declarative Syntax

## Objective
Create and run a Jenkins Declarative Pipeline with Initialize, Build, Test, and Deploy stages.

## Files
- `Jenkinsfile`: Declarative pipeline configured for a Linux Jenkins agent.
- `index.html`: Small sample application used by the Test and Deploy stages.

## Run in Jenkins
1. Create a new **Pipeline** job.
2. Choose **Pipeline script from SCM**.
3. Select **Git** and enter this repository URL:
   `https://github.com/DeeptiBaghel-hub/jenkins-cicd-pipeline.git`
4. Set **Credentials** to **- none -** for this public repository.
5. Set **Branch Specifier** to `*/main`.
6. Set **Script Path** to `Jenkinsfile`, then Save.
7. Click **Build Now** and open **Console Output** or **Stage View**.

## Expected stages
1. Initialize
2. Build
3. Test
4. Deploy

The Deploy stage is a local demonstration: it copies `index.html` into a workspace folder named `deploy`. It does not publish to a live server.

## Linux note
This pipeline uses `sh` commands, which are suitable for a Linux Jenkins agent. Windows agents use `bat` instead.
