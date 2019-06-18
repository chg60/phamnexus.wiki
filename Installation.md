In order to use this application you must have a local installation of MySQL Community Server (I recommend a version no lower than 5.7, and no higher than 8.0.15). On MacOS, this can be installed by navigating to [mysql.com](https://downloads.mysql.com/archives/community/) and choosing the desired Product Version and Operating System. On Windows, the easiest way to install MySQL is by using the [MySQL Installer](https://dev.mysql.com/downloads/installer/). On Linux, the easiest way to install MySQL is by using your system's package manager from the command line. In all cases, when installing modern versions of MySQL (8.0+), you will be prompted to choose encryption settings - use the new encryption settings, not legacy ones (unless you have existing programs on your machine that you know will be broken if you don't choose legacy).

# MacOS (only tested on MacOS 10.12+)
A standalone application is available [MacOS-version1.0.2.zip](https://github.com/chg60/phamnexus/blob/master/MacOS-version1.0.2.zip) which when unzipped will leave you with a Mac Application bundle called PhameratorNexusBuilder.app. This bundle can be placed in your Applications folder (or anywhere else on your machine), and will run when double-clicked like any other application.

The program can also be run from source if python3, pymysql, and requests are all installed. An intuitive Python3 installer can be found at [python.org](https://www.python.org/downloads/). Once Python3 is installed you can install the other dependencies by opening the the Mac Terminal and executing the following commands:
1.  sudo pip3 install pymysql
2.  sudo pip3 install requests

# Windows (only tested on Windows 10)
No standalone application is available yet, so the application must be run from source. This requires that python3, pymysql, and requests are all installed. An intuitive Python3 installer can be found at [python.org](https://www.python.org/downloads/). If prompted, you should let the installer add Python3 to your path. Once Python3 is installed you can install the other dependencies by opening Windows Powershell or the command prompt and executing the following commands:
1.  pip install pymysql (or pip3 if you have python2 binaries also in your path)
2.  pip install requests

Once the dependencies are installed the application can be run from source. On some Windows operating systems, you may be able to double click on \_\_main\_\_.py to execute the application.

# Linux (only tested on Ubuntu 14.04+)
No standalone application is available yet, so the application must be run from source. However, a template .desktop file is available - when the "Path=" line is filled in properly (path to your downloaded copy of this repository), and execution privileges are granted, this file will let you double-click to execute the application.

The program is written in Python3, available from [python.org](https://www.python.org/downloads/) or by running _sudo apt-get install python3_ in the Gnome Terminal. The dependencies aren't always installed on all distributions, so you may need to execute the following commands in the Gnome Terminal in order to run the program (substitute apt-get with your distribution's package manager):
1.  sudo apt-get install python3-pip
2.  sudo apt-get install python3-tk
3.  sudo pip3 install pymysql
4.  sudo pip3 install requests

# SEA-PHAGES faculty (using 2017 SEA-VM)
No standalone application is available yet, so the application must be run from source. However, a .desktop file is available that should allow you to double-click to execute the application. The following commands, when executed from the Terminal, should set you up such that you can run the application without any further steps.
1.  sudo apt-get install python3
2.  sudo apt-get install python3-pip
3.  sudo apt-get install python3-tk
4.  sudo pip3 install pymysql
5.  sudo pip3 install requests
6.  git clone https://www.github.com/chg60/phamnexus.git

Run the application either by opening your file browser, navigating to phamnexus, and double-clicking the file with an icon, or by typing _python3 phamnexus/\_\_main\_\_.py_ in your Terminal

# Run from source
On all systems, assuming the dependencies are all met, the application can be launched from source code from your favorite command prompt by running _python3 \_\_main\_\_.py_.