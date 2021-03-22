# Lecture

## Why Source Control?

* Track and Manage changes to code
* No longer storing code locally
* Source of truth

## Protect the Code

* Code Reviews - all code in source control should be reviewed by someone else
* Pull Requests - not all code needs to be committed to the repository immediately
* Rollbacks - 

## Version Control

* Manages a version of the code
* Allows for comparisons and differences

## Source Control Best Practices

* Don't commit passwords/secrets
* Write good commit messages - they need to make sense to others in the team
* Branching best practices
* Commit often
* Test before committing - put all of your tests into the CI process

## Git Branching

* A branch is a scope of work
* Gitflow - explains how branches should be named
* Master/Main - Source of Truth, this is production code. Should only be one Master/Main branch.
* Develop - Staging environment, what is about to be put into production. Should only be one Develop branch.
* Feature - Every single feature gets merged into the develop branch. Can have multiple Feature branches.

# Projects

## Prerequisites

* GitHub Account
* Visual Studio Code

### Project 1 - Visual Studio Code with Git and Github

* VS Code contains built-in Source Control
* We can see history of Commits, File History, Branches
* There are multiple Git extensions available in VS Code

### Project 2 - Working through push conflicts

* Merge Conflicts 

### Project 3 - Contributing to an open source project