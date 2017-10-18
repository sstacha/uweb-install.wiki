These instructions are intended to be use to set up various development tools after a successful [[uWeb Installation|Easy Install Instructions]]

INTEGRATION WITH GITHUB Desktop
---------------------------------
GitHub Desktop is a great tool for reviewing and diffing files before committing and pushing changes.  It is relatively straightforward except you have to remember that when you click the plus be sure to change the default setting of clone to add.  Pick the website direcotry and you are good to go.

INTEGRATION WITH PyCharm IDE
----------------------
These instructions are for linking your new website project to pycharm.  JetBrains has several great products and I highly recommend them.  The general concepts though should be the same for most tools.
todo: get some help to create wiki pages for these types of instructions per tool; could also use other os's for above too

 - create new project
    - select django from left side
    - then pick the website directory
    - if <home>/.pyenv/uweb/ or .../uweb/ is not selected pick it 
    - It will tell you the directory is not empty and ask to build from existing sources; say yes
 
 IT SHOULD DEFAULT EVERYTHING AFTER THAT.  IF NOT:
 - click the wrench or go to project properties
    - under languages and frameworks choose Django
        - enable django support
        - set project to <install dir>/uweb/website (ex: /Users/sstacha/dev/uweb/website)
        - set settings to docroot/settings.py if it doesn't default
        - should automatically set manage.py for manage script
    - under build, execucution, deployment
        - under Console choose Python Console
            - set working directory (to website)
            - check add source roots to have them autoload
        - under Console choose Django Console
            - set working direcotry (to website)
            - check add source roots to have them autoload
 - drop down the empty dropdown and choose run configurations / edit configurations
    - click the + and select django server
    - name it website (or whatever you like)
    - set working directory to website
    - leave everything else default
 - click run or debug
 - open localhost:8000 in browser; should show django default ready for development screen
 
 NOTE: if you see a msg about migrations to apply then open terminal and run ./makemigrations and ./migrate
