# Lecture

## AWS and Azure Billing

* Set your Budgets and Billing Alerts within each platform

### Set up Azure and AWS CLI:

* Azure - https://docs.microsoft.com/en-us/cli/azure/install-azure-cli
* AWS - https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html

### Configure:

* Azure - from PowerShell, run "az login"
* AWS - from PowerShell, run "aws configure". You may need to go to IAM in the AWS Console and create a user. This creates an AWS Access Key and an AWS Secret Access Key

## Developer Theory

* Immutable - You can start code change (Terraform)
* Mutable - change all you want, but environment stays the same (Ansible)
* Declarative - tell me what to do, not how to do it (Terraform, CloudFormation, Go). Describe the outcome.
* Imperative - Tell me how to do it (Java, C#, C++). Explicit instructions. 
* Object Oriented (OOP) - Used to structure a program into simple pieces of code
* Procedural Programming - A set of steps. Imperative
* Functional Programming - Like a Math Function. Declarative. 
* Idempotence - Making the same call without the result changing
* Regression testing - Test to confirm that code hasn't affected existing features
* Unit testing - tests functionality of a specific piece of code
* Mock testing - approach to unit testing which allows for assertions. Like a confirmation of output.
* Linting - checking code for syntax correctness. Static code analysis tool used to flag programming errors, bugs, stylistic errors, and suspicious constructs.

* PowerShell uses Pester for Unit Testing. PSScript Analyzer is a good linter for PowerShell
* Python uses assertions with the unittest package.

## Terraform v Ansible

* Terraform - Infrastructure-as-Code, creating the environment
* Ansible - Configuration Management

# Labs

## Prerequisites

* Dev/Work Machine
* Azure Account
* AWS Account


## Project 1: Setting up a dev environment from start to finish

* Install Visual Studio Code - https://code.visualstudio.com/
* Install the PowerShell extension. Create a test.ps1 file
* Install the Python extension. Create a test2.py file

## Project 2: Reusable and clean Python Code

* Install Python3 from MS Store, and associate this as Interpreter Path in VS Code
* Install boto3 using pip

## Project 3: Reusable and clean PowerShell Code

* Install AZ PowerShell Module

## Project 4: Linting in PowerShell and Python

* Install pylint for Python Linting
* Install PSScriptAnalyzer for PowerShell Linting

## Project 5: Testing in PowerShell and Python

* Install Pester for PowerShell



