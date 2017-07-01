# Git
* Download "**_Git-2.13.2-64-bit.exe_**", in order to have the git command line
* You can also download the "**_GitHubDesktopSetup.exe_**" in order to have a desktop UI to manage the repositories

# Jenkins
* Download the "**_jenkins.war_**"
* Follow the guide you can find on the [Jenkins site](https://jenkins.io/) in order to set up and run the local Jenkins instance
* Create a Build Triggers of type "**__Poll SCM__**", pointing at github.com with your github credentials and set a schedule using the Cron syntax (`H/5 * * * *` for instance, meaning that the poll on the git repository is performed any 5 minutes)