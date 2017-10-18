# Installation HOWTO

A uweb development installation can be broken down into 3 basic parts.  
* Installing pre-requisite programs if needed
* Installing the base django project and uweb application
* Setting up and configuring your website code base

## Prerequisite Installation and Configuration
* install pyenv and pyenv-virtualenv
* configure python 3.x and create a pyenv virtual directory called uweb

[[Prerequisite Steps|Prerequisite Detailed Steps]]: My Documented Steps used for OSX and Ubuntu if you find it helpful

## Install base django project and uweb application
* clone this project into your installation directory of choice (recommend your home directory to prevent permission problems)
``` ShellSession
git clone https://github.com/sstacha/uweb-install.git uweb 
cd uweb
```
* set the base install folder to use the uweb virtual environment you set up previously
``` ShellSession
pyenv local uweb
NOTE: will create a .python-version file
    that will automatically set the environment when you cd to this direcotry or below and release when you leave
```
* install the uweb application and configure
``` ShellSession
cd scripts
./install-uweb.sh
```
* (optional) install the uweb example files for reference
``` ShellSession
# make sure you are in the scripts directory
./install-examples.sh
```
NOTE: if anything goes wrong you can look at the steps the scripts were running or follow the [[Manual Install Instructions|Manual Install Instructions]]


A uweb production installation is very simialar with a few additional steps.
* Installing pre-requisite programs if needed
* Installing the base django project and uweb application
* installing your website code base that you set up previously in development
* installing a production webserver
* installing a wsgi passthrough
* hardending with a few configurations and extra django commands

[[Production Install Steps|Production Ubuntu Server Detailed Steps]]: My Documented Steps used for Ubuntu Server if you find it helpful

It is important to note that 90% of this follows a normal django installation.  If all else fails you can simply follow those instructions and then copy the uweb files in place manually.  Also, if anyone would like to provide markdown for installation steps for other OS's I would be happy to link them.