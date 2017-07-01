# Git
* Download "**_Git-2.13.2-64-bit.exe_**", in order to have the git command line
* You can also download the "**_GitHubDesktopSetup.exe_**" in order to have a desktop UI to manage the repositories

# Jenkins
* Download the "**_jenkins.war_**"
* Follow the guide you can find on the [Jenkins site](https://jenkins.io/) in order to set up and run the local Jenkins instance
* Create a Build Triggers of type "**_Poll SCM_**", pointing at github.com with your github credentials and set a schedule using the Cron syntax (`H/5 * * * *` for instance, meaning that the poll on the git repository is performed any 5 minutes)

# IntelliJ IDEA
* Download and install the latest stable version of IntelliJ
* Open the repository using "**_git_**" as source: this will let you manage the repository through the IntelliJ plugins
## Configuring a project
* Add the **_java SDK_** and **_scala SDK_** to your "**_External Libraries_**": this will let you use java and scala compilers in your project (otherwise you cannot create scala and java classes)