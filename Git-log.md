# Git log

The `git Log` command allows you to view information about previous commits that have occurred in a project. The simplest version of the log command shows the commits that lead up to the state of the currently checked out branch. These commits are shown in reverse chronological order.

To check the logs type

         # check for commit hashes
           $ git log
You should get something similar to this

![edit button](https://duncantheeduncan.github.io/my-git-images/AppFactoryGettingStartedGuides/GettingStartedwithGit/logs.png)


# Git revert

There are two ways we can roll back to your previous state of the project

1. If you want to play around with the code in any way. this method does not allow you to make any commits

         # check for commit hashes
           $ git log
         # Choose any commit of your liking i.e. 5425032517e3428265d7cda1ce91876a86084c57
           $ git checkout 5425032517e3428265d7cda1ce91876a86084c57

2. You can roll back by creating a new branch. Back to your project.

         # removing any commits you might have created and did not push them
           $ git reset --soft HEAD~1 # incase you made any commits
         # Check the commit hashes
           $ git log
         # Revert and create a new branch
           $ git checkout -b initial-state 9d9a96f5351e2a871a2a491938c8b7f4ddb56d04

You just created a new branch that has the work from your first commit, if you run that on the browser the content will change. You won't be merging these changes simply because **you don't have to :smile:**, I mean it will mess up your code. now go back to the main/master branch

