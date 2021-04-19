# Lecture

## Common Security Doubts

* We aren't big enough to be a target
* Haven't been hacked before
* My Code has been reviewed so its OK
* We don't have anything to steal
* We have a firewall, we're secure

## Risk of Public Safety

* Passenger hacks into multiple Boeing 747s while in flight. gets close to flight controls
* FBI felony car stop maneuver includes emitting signal to turn off the engine, lock doors and deploy airbags 

## The Usual Suspects

* Nation States
* Crime Syndicates
* B2B
* Internal

## Shift Left

* Find bugs and issues while testing code and infrastructure
* Enable Code Scanning
* Find the defects as early as possible in the pipeline
* Don't as for forgiveness later!!

## Checkov

* [www.checkov.io](www.checkov.io)
* Software by company called bridgecrew
* Have scanned the entire Terraform public registry - found that nearly 1 in 2 modules in Terraform are misconfigured
* Very AWS focused at the minute, gap exists to contribute to Azure Policy templates

## Securing Pipelines

* Don't bake credentials into pipelines, use secrets
* Separate projects out
* Use pipeline templates to ensure security processes are enforced
* Use Microsoft-hosted pools over self hosted
* Separate agents for each project
* Minimize scope of service connections

## Azure Key Vault and AWS Secrets Manager

* Secret Retrieval
* Centralized Management of Passwords
* Automatic Rotation

## Azure RBAC and AWS IAM

* Permissions for the Cloud
* Assign a team or a department to a group for management, not individual users

## Azure MSI and AWS Instance Profiles

* Only the app can pull the secrets

## Azure Policy

* Define custom rules in Azure using JSON and assign them to Resource Groups, Subscriptions and Management Groups
* Create automated responses to compliance changes

## Key Takeaways

* Security is something you just do, its not an additional task
* You never know if your doing it right
* Get familiar with Cloud IAM and Secret Stores
* Use 3rd Party tools to help
* Shift left

## AZSK

* [Secure DevOps Kit for Azure](https://azsk.azurewebsites.net)
* ARM Template Scanning
* PS scripts that routinely scan Azure environment for errors/misconfiguration