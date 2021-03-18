# Lecture

## What is Infrastructure as Code?

* Defining your infrastructure with code and managing it like a software developer
* DevOps Culture: IaC supports the effort to bridge gaps and improve collaboration

## Why its Different?

* It takes considerably less effort to deploy an environment
* The environment is defined in code which means software development tools like linting and source control can be applied to infrastructure

## Benefits of IaC

* Reduce the risk of change
* Faster Iteration
* More Reliable Systems
* Faster DR
* Improved speed of troubleshooting
* Governance and Security

## Self Service Infrastructure:

* Businesses what users to be able to get their own infra/servers without having to engage with ops.
* There is a big cost upfront for time to write the IaC but payoff comes after in the long-run.

## Core Practices of IaC

* Define everything as Code
> Reusability
> Consistency
> Transparency
* Validate and Test
* Small Simple pieces that you can change independently

## Configuration Management vs Infrastructure Provisioning

* Chef/Puppet/Ansible are used to enforce configurations on a Server OS (incl Windows)
* Terraform is for Infrastructure Provisioning (Ansible can do this as well, but not as well as Terraform)

## Which tool to Use?

* ARM - IaC for Azure
* AWS - IaC for AWS
* Terraform - IaC for everything

## Terraform Concerns

* Will I get less functionality
* What does it cost?
* I only use one Cloud right now

## Pulumi vs Terraform

### Pulumi

* Use Programming languages like Python and Javascript to manage Infra
* Harder to transition to
* Better higher level abstraction

### Terraform

* Uses its own language (HCL)
* Easier to understand and learn
* Functional limitations, relies on Terragrunt for high level abstraction and functionality

## Types of Testing

* Static Analysis - Testing Code without running it
* Unit Testing - Testing a single unit
* Integration Testing - Testing the functionality between two or more units
* End-to-End Testing - Testing an entire infrastructure from the ground up

# Projects

## Prerequisites

* Dev Machine
* Azure Account with CLI installed
* AWS Account with CLI Installed

## Project 1 - Build an ARM Template for VM Deployment in Azure

* Install ARM Extension in VS Code

### Components of an ARM template

* $schema - Schema version of the ARM template
* contentVersion - Hasn't changed since ARM templates went GA
* parameters - Allows us to customize input to pass into ARM templates
* functions - Allows us to define custom functions that can be reused
* variables - Temporary storage of a value you want to use
* resources - Where resources are defined
* outputs - Allows us to output information after the template is deployed

## Project 2 - Building a Terraform module to create a Virtual Network in AWS

* Go to Terraform.io and download the CLI.
* Extract the file to a folder, and then create an Environment Variable that points to it.
* Open PowerShell and run ```terraform version ``` to make sure it is installed.
* Install the Hashicorp Terraform extension in VS Code

* ```terraform init``` - this initializes the terraform directory and downloads the provider
* ```terraform plan``` - shows what will happen when you apply the configuration
* ```terraform apply``` - runs ```terraform plan``` first, and then once you confirm it will deploy the resources
* ```terraform destroy ``` - tears down the deployed resources

## Project 3 - Testing infrastructure-as-code

* Install Go on your machine - [https://golang.org/doc/install](https://golang.org/doc/install)
* From PowerShell, run ```go version``` to display the version and confirm that Go is installed

## Project 4 - Azure Bicep

* Bicep acts as a compiler for JSON files
* Documentation - [https://github.com/Azure/bicep](https://github.com/Azure/bicep)
* Install Bicep from Microsoft
* Install Bicep VS Code extension
