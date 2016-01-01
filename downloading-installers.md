At the Sydney AUG, a couple of people mentioned the need for downloading install files ahead of time (especially in relation to proxies). While the script now contains support for HTTP proxies (for those who require it in their organisation), I felt it would be good to document how you can download files (such as installers) ahead of time and where they should be stored.

To download an installer ahead of time:

1. Ensure the script has been configured (i.e. run once to gather the script config)
1. Download any installers you would like and store them in the directory you have configured in the rootInstallDir configuration item in settings.cfg
1. The script will then pick up that the latest files are already there when you are trying to install each of the applications. The installers that should be downloaded are:

* Bamboo - .tar.gz
* Confluence - .tar.gz
* Crowd - .tar.gz
* Fisheye - .zip
* JIRA - tar.gz
* Stash - .tar.gz