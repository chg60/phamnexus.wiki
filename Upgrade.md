The MacOS application has a self-updating function, which when run (from the Help menu by the user) will check for an updated version at GitHub. If one is available, it prompts the user asking whether they want to download the updated version. Choosing yes will result in the program downloading the .zip file from GitHub, unzipping it, and deleting the .zip file. The extracted application bundle will be in your Downloads folder.

This feature is not yet available in Windows or Linux versions, so upgrading to a more recent version is a more manual task that involves updating one's local copy of the phamnexus repository.

# SEA-PHAGES Faculty (SEA-VM)
As the SEA-VM uses a Linux operating system, the automated updater that exists in the bundled MacOS application will _not_ work. However, clicking _Help_ > _Check for Updates_ should result in a message box letting you know whether updates are available. In order to update the application in the simplest way possible (don't need the Terminal, and should never encounter "git cannot resolve file differences" errors), close the application, delete your local copy of this repository, download a new zipped copy of this repository from the [phamnexus home](https://github.com/chg60/phamnexus/) page, and unzip it in your preferred installation directory. This can be done from the Terminal if you prefer, by running the following commands from the directory where you have the repository installed:
1. _sudo su_

Enter password: (this is the SEA-VM faculty login password)

2. _rm -r phamnexus_

3. _git clone https://www.github.com/chg60/phamnexus.git_
