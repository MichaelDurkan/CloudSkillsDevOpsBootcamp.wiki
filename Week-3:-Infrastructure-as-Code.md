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

