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

## YAML Pipelines

* Most CI/CD Tools give you the ability to use YAML. Learn to use this as opposed to using the GUI
* YAML can be use to templatize steps in the pipeline

## Securely Storing Secrets

* GitHub Actions
* Azure DevOps - all managed using Azure KeyVault

## CI/CD is not just for Applications

* Infrastructure
* Database Administration
* 3rd Party Artifacts - Packages, executables, and installable software

## Real World Examples

* Golden Images - Use HashiCorp Packer to codify server images for VMware/AWS/Azure/Hyper-V
* Chocolatey - Windows Packaging Tool
* ESXi Hosts
* Docker Containers

## Tips and Tricks

* Use pipeline templates for common code
* For CI, speed is key. 
* Secure your pipelines

## How to Get Started

* Be creative, think of a repetitive task and apply CI/CD to it
* Use on-prem agents
* Store scripts in version control - write scripts -> run scripts -> evaluate scripts -> report results
* Start Slow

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

### Example GitHub Commands

```git clone https://github.com/MichaelDurkan/ci-pythonapp.git``` - Clones a GitHub repository locally

```git checkout -b "feature/updatewebpage"``` - Creates a new "feature" branch

```git status``` - Checks what branch we are in and also if any changes need to be committed

```git config --global user.email durkanm@gmail.com``` - This command authenticates you from your local machine into GitHub allowing you to push changes

```git commit -m "Updated Webpage"``` - Commits the code with a message

```git push --set-upstream origin feature/updatewebpage``` - Pushes the new branch back to the GitHub repository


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