# Configuring the git user account

Now that you have Git installed, you should configure it so that the generated commit messages will contain your correct information. But first, you need a GitHub [account](https://github.com/) once that is done kindly come back to your terminal

To allow Git to know who to associate your changes with, you gonna need this `git config` command. You need to provide your name and email address because Git embeds this information into each commit you do.

There are two ways you can do that:

1. Configure only the project you want specifically (**note** `there is no --global` and it can be done inside the project)

`$ git config user.name "Your Name"`

`git config user.email "youremail@domain.com"`

2. Configure your whole machine to use one setting

From the root folder type
 
    $ git config --global user.name "Your Name"
    $ git config --global user.email "youremail@domain.com"

After you have done one of the options from above, you must verify your configurations by typing `$ git config --list` 

    Output
    user.name=Your Name
    user.email=youremail@domain.com

