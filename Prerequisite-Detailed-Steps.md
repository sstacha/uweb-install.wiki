OSX INSTALL DEPENDENCIES (TO BE RUN ONCE) 
--------
``` ShellSession
# pv not needed until database migrations
# INSTALL PV (used to give a % complete on the import)
# brew install pv
```

INSTALL pyenv
``` ShellSession
brew install pyenv
```
NOTE: don't forget to set your bash profile with
- add to profile: 
``` ShellSession 
if which pyenv > /dev/null; then eval "$(pyenv init -)"; fi
```

INSTALL pyenv-virtualenv
``` ShellSession
brew install pyenv-virtualenv
```
NOTE: don't forget to set your bash profile with
- add to profile: 
``` ShellSession
if which pyenv-virtualenv-init > /dev/null; then eval "$(pyenv virtualenv-init -)"; fi
```

INSTALL latest 3.x version of python
``` ShellSession
pyenv install 3.6.2
```

SET GLOBAL ENV FOR TERMINAL IF NOT OVERRIDDEN
``` ShellSession
pyenv global 3.6.2
```

SET VIRTUAL ENV FOR speweb to point to the 3.x version
``` ShellSession
pyenv virtualenv 3.6.2 uweb
```


Ubuntu Server INSTALL DEPENDENCIES (TO BE RUN ONCE) 
--------
INSTALL PRODUCTION (ASSUMING UBUNTU SERVER)
--------
Even personal websites should have a staging or development installation (usually your laptop for new development work) and a production installation (usually an always on machine or hosted server).  I am not going to cover why we want to do this here.  I will put together a video or wiki page to explain that later.  This will only be the steps to get a production server installed and configured.  

In production, is is a good practice to set up a user for this purpose and log in or sudo as them to do everything instead of doing it as yourself.  This way if you (the administrator) leave you don't have to change much except add the new user and modify the sudoers file.  Scripts and such are written expecting a uweb user and www-data group.
If you choose to use your own user and group instead just modify the scripts after you copy them.

To set up the user and group on the server:
``` ShellSession
# set up our required users and groups we need
sudo getent group www-data || sudo groupadd www-data
sudo id -u uweb &>/dev/null || sudo useradd -g www-data -m -G sudo uweb
sudo usermod -a -G www-data uweb
# set the new uweb users password so we can sudo commands as them if needed
sudo passwd uweb
# test that you can sudo to uweb to do stuff
sudo su - uweb
```
Essentially, we will be following the same install steps above again but installing from apt-get instead of brew

 - Instead of installing to a directory that makes since on your development machine like <home>/dev/projects we want to install to something that makes sense for a production machine.  
``` ShellSession
cd ~        
```
- Instructions to install pyenv from post here: https://askubuntu.com/questions/865554/how-do-i-install-python-3-6-using-apt-get
``` ShellSession
# make sure our environment packages are up to datesudo apt-get update
sudo apt-get upgrade
# base required files
sudo apt-get install -y build-essential libbz2-dev libssl-dev libreadline-dev libsqlite3-dev tk-dev
# optional scientific package headers (for Numpy, Matplotlib, SciPy, etc.)
sudo apt-get install -y libpng-dev libfreetype6-dev
# optional text based browser for testing
sudo apt-get install -y lynx
# NOTE: make sure you are uweb; if not:  sudo su - uweb
# run installer
curl -L https://raw.githubusercontent.com/yyuu/pyenv-installer/master/bin/pyenv-installer | bash
# add the following lines to your ~.profile or ~.bashrc
export PATH="~/.pyenv/bin:$PATH"
eval "$(pyenv init -)"
eval "$(pyenv virtualenv-init -)"
# reload your shell and make sure it works by echo $PATH and searching for .pyenv
pyenv install 3.6.2
pyenv global 3.6.2
pyenv virtualenv 3.6.2 uweb
```
