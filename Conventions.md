# Git
[Angular commit message format](https://github.com/angular/angular/blob/main/CONTRIBUTING.md#-commit-message-format)  
[Angular commit message convention](https://docs.google.com/document/d/1QrDFcIiPjSLDn3EL15IJygNPiHORgU1_OOAqWjiDU5Y/edit)

# GitHub
Before contributing:
1. Create an issue
1. From the issue, create a branch
1. Create a pull request 

# Code

# Release
## Process

In [ruthenium settings](https://github.com/my-cloud/ruthenium/settings), `General` tab, `Pull Requests` section:
* Uncheck `Allow squash merging`
* Check `Allow rebase merging`

![image](https://user-images.githubusercontent.com/25606221/191467392-4319ebb5-3af0-40b3-a1e1-785fc0b20753.png)
* Uncheck `Automatically delete head branches`

![image](https://user-images.githubusercontent.com/25606221/191467531-ab46c08e-757a-43ac-8179-643ad53c7abb.png)
* Open a pull request from dev to master
* Merge
* Check `Allow squash merging`
* Unheck `Allow rebase merging`
* Check `Automatically delete head branches`

The tag and release are automatically created using [semantic-release](https://github.com/go-semantic-release/action)

## Versioning
https://semver.org/