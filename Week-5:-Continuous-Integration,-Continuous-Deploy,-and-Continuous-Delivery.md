# Lecture

## Difference between CI, CD, and CD

* Continuous Integration – Automating the process of merging code back into master
* Continuous Delivery – Extending CI by deploying new merged code into the environment for testing, qa, and production
* Continuous Deployment – Extending continuous delivery by removing human intervention from the CI/CD process.

## Which Tool to Use?

All similar, all use the same concepts:

* Azure DevOps
* Github Actions
* AWS Code Deploy
* Jenkins
* CircleCI
* TravisCI

# Projects

## Project 1 - Deploying a C# web app via Azure DevOps

* From Marketplace, "Create Resource" and click "DevOps Starter"
* .NET Application
* .NET Core Application
* Windows Web App
* Provide GitHub credentials as this will create a Repo in GitHub and place our app code and arm templates
* Code can be changed and re-deployed using GitHub Actions. This is all monitored in Azure

### Artifact

* Finished packaging of the application
* Both application and infra code required to deploy are zipped into separate artifacts

## Project 2 - Building without deploying in GitHub Actions

* Fork - takes a copy of another users GitHub repo into your own GitHub account

## Project 3 - Deploying Terraform using GitHub Actions

*

## Project 4 - Setting up Continuous Monitoring

## Project 5 - Artifacts and Packages in CICD

* Artifacts are pipelines that are packaged scripts

## Project 6 - Creating AWS CodeDeploy

* AWS has its own GitHub style repository
* CodeCommit - Source Code
* CodeArtifact - Artifacts
* CodeBuild - Build
* CodeDeploy - Deploy