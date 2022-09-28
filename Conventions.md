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
* Create a branch from dev named with the next version number
* Open a pull request from this branch to master
* Merge
* Check `Allow squash merging`
* Unheck `Allow rebase merging`

The tag and release are automatically created using [semantic-release](https://github.com/go-semantic-release/action)

## Versioning
https://semver.org/