PhamNexus is written in the Python3 programming language. It interacts with local instances of MySQL databases with the assumption that they are compliant with the current [schema used with Phamerator](https://github.com/SEA-PHAGES/pdm_utils/tree/master/misc/schema).

# Dependencies
In order to run the program, the following must exist on your machine:
* MySQL (version 5.7 recommended)
* Python3
* Python3 modules _pymysql_, _tk_, _numpy_, and _requests_
* Git

# Run from source
On all systems, assuming the dependencies are all met, the application can be launched from source code from your favorite command prompt by running the following commands:
* _cd /path/to/phamnexus/directory_
* _python3 \_\_main\_\_.py_

# Linux (tested Ubuntu 14.04+)

NOTE: This is the easiest in terms of obtaining the dependencies, but will require some additional setup if you don't have a computer that runs Linux (either natively or through a virtual machine).
* MySQL
  * Open a terminal
  * Substitute your Linux distribution's default package manager in the following command:
    * _sudo apt install mysql-server_
  * You should be prompted for a root password during the mysql-server installation. Use whatever password you want, but don't forget it.
* Python3 and packages
  * Open a terminal
  * Substitute your Linux distribution's default package manager in each of the following commands:
    * _sudo apt install python3_
    * _sudo apt install python3-pip_
    * _sudo apt install python3-tk_
  * Use the pip package manager to install the remaining dependencies
    * _sudo pip3 install pymysql_
    * _sudo pip3 install requests_
    * _sudo pip3 install numpy_

* Git
  * Open a terminal
  * Substitute your Linux distribution's default package manager in the following command:
    * _sudo apt install git_
  * Now you can retrieve a copy of PhamNexus by running: _git clone https://www.github.com/chg60/phamnexus_

# MacOS (10.12+)

NOTE: This is not for the faint of heart.
* MySQL 5.7 
  * Download the MySQL 5.7 installer from [mysql.com](https://downloads.mysql.com/archives/get/file/mysql-5.7.26-macos10.14-x86_64.dmg)
  * Follow the installation instructions [here](https://pdm-utils.readthedocs.io/en/latest/installation.html#mysql)

* Python3 and packages
  * Download the installer from [python.org](https://www.python.org/ftp/python/3.7.4/python-3.7.4-macosx10.9.pkg)
  * Launch the program and follow the instructions
  * Open a terminal
  * Type the following at the command prompt: (you may be prompted for your computer password)
    * _sudo pip3 install pymysql_
    * _sudo pip3 install requests_
    * _sudo pip3 install numpy_

* Git
  * The easiest way to install git on macOS is to run the following command in a terminal: _git --version_
  * You will be prompted to install git through Xcode tools - do it, and you'll be all set.
  * If you open a new terminal window you should now be able to retrieve a copy of PhamNexus by running the following command: _git clone https://www.github.com/chg60/phamnexus_

# Windows
We do not recommend using PhamNexus on Windows. The base functionality of the program is retained (meaning you will be able to choose your phages and output a Nexus file), however because of the case-insensitivity inherent to Windows operating systems, some of the operations interacting with MySQL are prone to encountering issues (e.g. updating local copy of "Actino_Draft" database is impossible because Windows stores it as "actino_draft")
