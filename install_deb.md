# Disclaimer (outdated)

The package and repositories are outdated. 
It was created for test purpose and will not be updated until the project reach it's first release. 
If you want to install the development version, please, follow [this tutorial](install_sources).

#Intstall on Debian/Ubuntu

Aversive++ project provide a Private Debian Repository.

##Adding the private repository

It has been tested with Debian and Ubuntu, but should work with any apt-based distribution.
You can try to execute the following commands to install the private repository. 
You must execute these commands with root access. The best way to do that is to copy/past this code in a script file, and execute it with `sudo` :

`install_aversiveplusplus.sh`
```bash
#!/bin/bash

## Add the deb repository to your sources.list
echo "deb http://deb.aversiveplusplus.com aversiveplusplus main" > /etc/apt/sources.list.d/aversiveplusplus.list

## Add the repos'key to your keys
wget -O - http://deb.aversiveplusplus.com/aversiveplusplus.gpg.key | apt-key add -

## Update
apt-get update

## Install
apt-get install aversive++
```

Don't forget to make the script executable !
```bash
chmod +x install_aversiveplusplus.sh
```

And then run the script
```bash
sudo ./install_aversiveplusplus.sh
```

The aversive++ package is installed.

##Getting a newer version

The package may be upgraded in the same time as your other packages : 
```bash
apt-get upgrade
```