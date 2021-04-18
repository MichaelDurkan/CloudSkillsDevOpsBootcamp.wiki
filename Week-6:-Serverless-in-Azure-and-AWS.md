# Lecture

## Why Serverless

* No more managing underlying infrastructure
* Focus on the Code
* Smaller footprint

## Pros and Cons

### Pros

* No infra to manage
* Highly scalable
* Pay for what you use

### Cons

* Data isn't stored
* Vendor lock-in
* Debugging for sysadmins may be difficult

## Scalability

* Auto-scaling
* Much better performance

## Azure Functions

* Can be created as Code-only or with an underlying Docker Container
* Great for backend code or scripts
* Can be used in almost any scenario

## Azure Web Apps

* Frontend Code
* Website/eCommerce
* Supports many languages
* Can run pure code or container

## AWS Elastic Beanstalk

* Frontend Code
* Supports multiple languages

## AWS Fargate

* Elastic Container Service
* Elastic Container Registry
* Elastic Kubernetes Service

## GKE Autopilot

* Serverless Kubernetes
* No nodes need to be managed
* Billed per pod

# Projects

## Project 1 - Build an Azure Function App

* Create a re-usable PowerShell Function which will create an Azure Function App 
* We then add a HTTP trigger, and modify the PowerShell Code contained in the HTTP Trigger to output onto the screen

## Project 2 - Build an Azure App

* Create an Azure Web App. The steps involved in this are:

1. Create an App Service using a Terraform module in VS Code.
2. Connect to GitHub Repo to deploy a Java SDK Web App
3. The Java App can be used with CI/CD, any changes to the main branch will automatically redeploy


## Project 3 - Deploy an Azure Web App via CICD in GitHub Actions

This project deploys the same Java Web App that was deployed in project 2, but this time it will be done using GitHub Actions

## Project 4 - Create a Lambda function

* As a prerequisite, you need to install Node.js and NPM from [here](https://nodejs.org/en/download/). This will also install Chocolatey
* Run ``npm install -g serverless`` 

## Project 5 - Security for Serverless apps

## Project 6 - Monitoring Serverless apps in Azure


