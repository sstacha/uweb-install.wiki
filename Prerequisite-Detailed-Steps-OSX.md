INSTALL DEPENDENCIES (TO BE RUN ONCE) 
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
