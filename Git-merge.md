# Git merge

Merging is Git's way of putting a forked history back together again. The `git merge command` lets you take the independent lines of development created by the git branch and integrate them into a single branch.

You will be merging the master/main branch with the add_light_effect branch. If you would remember the main/master branch does not have the bulb effect so first make sure you're on the right branch

     # git checkout to switch to the receiving branch
       $ git checkout master
       $ git merge add_light_effect

The changes have been merged locally if you type

     # checking the state of the local repo
       $ git status
     # Output
     # On branch main
     # Your branch is ahead of 'origin/main' by 1 commit.
     # (use "git push" to publish your local commits)

      # nothing to commit, working tree clean

This simply means the `git merge` command only called the changes that are available online to your current branch. To match these changes you will have to **push** from the branch you were merging from.


     # push up the changes 
       $ git push -u origin main
     