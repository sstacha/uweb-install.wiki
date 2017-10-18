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
```
- Follow all instructions up to and including create and install uweb environment; skip all development integrations since we don't need them
``` ShellSession
pyenv install 3.6.2
pyenv global 3.6.2
pyenv virtualenv 3.6.2 uweb
pyenv local uweb
# to make sure it is set if no indicator: pyenv versions
pip install django
git clone https://github.com/sstacha/uweb-install.git uweb
mkdir website
cd website
git clone git://github.com/youruser/yourgitproject.git .
    
```

- install and configure our production webserver and uwsgi
``` ShellSession
# assuming you have sudo configured for your user and the administrator user in production to run all commands; google it if not
sudo su - uweb (if not already the application user)
# assuming using ubuntu server
# (optional) but recommended to download my uarchive script (into your home directory)
# instructions and information can be found @ https://github.com/sstacha/uarchive.  If not you will need to archive files on your own:
git clone https://github.com/sstacha/uarchive.git
# add this to your .profile
# uarchive settings
PATH=$PATH:$HOME/uarchive/bin
export UARCHIVE_HOME=$HOME/uarchive/archive
# reload your shell and get back to the website directory    
# install the web server
sudo apt-get install nginx
# archive the current copy of the existing file if it exists
archive /etc/nginx/sites-available/default
NOTE: if you didn't download the uarcive project you can just make a copy in case you need to put it back later
# copy nginx config file (replaces anything there!)
sudo cp -f $HOME/uweb/production_files/default /etc/nginx/sites-available/default
# if using consolidated storage (variable is set) set the file as current archived version
archive -c /etc/nginx/sites-available/default
    
# NOTE: NOT WORKING! SKIP TO GUNICORN INSTALLATION BELOW    
        <!-- # initialize uwsgi
        sudo mkdir -p /etc/uwsgi/sites
        sudo mkdir -p /run/uwsgi
        sudo chown <your user>:www-data /run/uwsgi  
            ex: sudo chown sstacha:www-data /run/uwsgi
        sudo chmod g+w /run/uwsgi
        echo "should have created and modified permissions for /run/uwsgi"
        echo "$(ls -al /run/)"
        # copy the uwsgi config in place
        sudo cp -f $HOME/uweb/production_files/uwsgi_uweb.ini /etc/uwsgi/sites/uwsgi_uweb.ini
        # test through uwsgi: todo insert commands and steps here
        sudo uwsgi --http :8080 --chdir $HOME/uweb/website --home $HOME/.pyenv/uweb -w docroot.wsgi
        # note: if something goes wrong to access uwsgi logs:
        sudo journalctl -xe
        # test thorugh nginx: todo insert commands and steps here
        lynx http://localhost     
        # set up uwsgi as a service so it loads on startup
        sudo cp -f $HOME/uweb/production_files/uwsgi.service /etc/systemd/system/uwsgi.service
        sudo systemctl enable uwsgi
        sudo systemctl start uwsgi
        sudo systemctl status uwsgi
        NOTE: if problems with uwsgi see original doc here: https://www.digitalocean.com/community/tutorials/how-to-serve-django-applications-with-uwsgi-and-nginx-on-ubuntu-16-04
        -->
    
NOTE: could not get uwsgi to work on python3 with pyenv on ubuntu server 16.04.  If someone does please send me the instructions.
NOTE: changing to Gunicorn for now; much easier and shouldn't need much prossessing with this minimalist approach
# from your website directory uninstall uwsgi if you have it installed
pip uninstall uwsgi
# install gunicorn
pip install gunicorn
# test that gunicorn install works
gunicorn docroot.wsgi
    open a new shell window and ssh back into the box
    lynx localhost:8000
        you should see the start using django page
        hit q then y to quit in the lynx session
        hit <ctl>-c to stop the gunicorn session
# set up gunicorn (wsgi) as a service so it loads on startup
sudo cp -f $HOME/uweb/production_files/gunicorn.service /etc/systemd/system/gunicorn.service
NOTE: if not using the uweb user and www-data group change the user and group in this script now
# enable and start our new gunicorn service
sudo systemctl enable gunicorn
sudo systemctl start gunicorn
sudo systemctl status gunicorn
# make sure it is running and check for pid file
ls $HOME/uweb/website
(you should see a uweb.sock file)
# re-start our nginx service and print the status to console to pick up the new config and uwsgi integration
systemctl stop nginx
systemctl start nginx
systemctl status nginx
# NOTE: to reload after making an edit
    sudo systemctl daemon-reload
    sudo systemctl restart nginx
# last step is to create and setup our database & static files from code
(from the website directory)
./manage.py makemigrations
./manage.py migrate
./manage.py collectstatic

# NOTE References for future lookups
https://gist.github.com/Atem18/4696071
https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-ubuntu-16-04
```
