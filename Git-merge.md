# Git merge

Merging is Git's way of putting a forked history back together again. The `git merge command` lets you take the independent lines of development created by the git branch and integrate them into a single branch.

You will be merging the master/main branch with the add_light_effect branch. If you would remember the main/master branch does not have the bulb effect so first make sure you're on the right branch

     # git checkout to switch to the receiving branch
       $ git checkout master
     # Make sure merging branch are up-to-date with the latest remote changes
       $ git pull  # Pulling  to see if there are any changes on the remote
       $ git merge add_light_effect


Changes have been merged now master branch contains the line of code added for bulb effect
