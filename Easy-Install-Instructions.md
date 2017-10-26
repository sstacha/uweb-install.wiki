# Installation HOWTO

A uweb development installation can be broken down into 3 basic parts.  
* Installing pre-requisite programs if needed
* Installing the base django project and uweb application
* Setting up and configuring your website code base

## Prerequisite Installation and Configuration
* install pyenv and pyenv-virtualenv
* use pyenv to install python 3.x and create a pyenv virtual directory for your website
  * instructions will use uweb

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
``` ShellSession
# change to our website django project directory for the rest
cd ../website
./manage.py secret_key set
./manage.py createsuperuser
```

NOTE: if anything goes wrong you can look at the steps the scripts were running or follow the [[Manual Install Instructions|Manual Install Instructions]] (May be out of date)

## Set up and configure your website code base
NOTE: if you already restored previously you obviously don't need to do any of this
``` ShellSession
NOTE: For this to work you can not create any files (readme or license); 
       make sure it is a blank repo!
NOTE: recommend naming project website for ease of sync later
1) Create the remote repository, and get the URL such as git://github.com/youruser/somename.git
(from website directory) 1b - 1c are optional
1b) rm -rf .git (if you have anything)
1c) echo "# website" >> README.md
2) git init
3) git add .
4) git commit -m 'initial commit comment'
5) git remote add origin [URL From Step 1]
6) git push -u origin master
```

A uweb production installation is very simialar with a few additional steps.
* Installing pre-requisite programs if needed
* Installing the base django project and uweb application
* installing your website code base that you set up previously in development
* installing a production webserver
* installing a wsgi passthrough
* hardending with a few configurations and extra django commands

[[Production Install Steps|Production Ubuntu Server Detailed Steps]]: My Documented Steps used for Ubuntu Server if you find it helpful

It is important to note that 90% of this follows a normal django installation.  If all else fails you can simply follow those instructions and then copy the uweb files in place manually.  Also, if anyone would like to provide markdown for installation steps for other OS's I would be happy to link them.