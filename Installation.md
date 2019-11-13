# Dependencies
In order to download and run the program, the following must be installed on your machine:
* MySQL (version 5.7 recommended)
* Python 3.5 or higher
* Python 3 modules _pymysql_, _tk_, _numpy_, and _requests_
* Git

We recommend the use of the [Anaconda package manager for Python 3](https://www.anaconda.com/distribution/) to facilitate installation of compatible versions of both Python 3 and the required Python modules.

# Run from source
On all systems, assuming the dependencies are all met, the application can be launched from source code from your favorite command prompt by running the following commands:
* _cd /path/to/phamnexus/directory_
* _python3 \_\_main\_\_.py_

# Linux (tested Ubuntu 14.04)
* Install MySQL
  * In a terminal, substitute your Linux distribution's default package manager in the following command:
     * _sudo apt install mysql-server_
  * You should be prompted for a root password during the mysql-server installation. Use whatever password you want, but don't forget it.
* Conda environment
  * _conda create --name phamnexus python pymysql numpy requests_
* Install Git
  * In a terminal, substitute your Linux distribution's default package manager in the following command:
    * _sudo apt install git_
  * Now you can retrieve a copy of PhamNexus by running: _git clone https://www.github.com/chg60/phamnexus_

# SEA-PHAGES Faculty
A copy of the 2017 SEA_VM containing the latest version of PhamNexus is available at [dropbox](https://www.dropbox.com/s/kpb4c941nkssxyx/SEAVM_2017.zip?dl=0).

# MacOS
You're on your own in terms of obtaining the appropriate dependencies, but it does run natively on MacOS. (I develop it on MacOS Mojave 10.14.6 using Python 3.8.0).

