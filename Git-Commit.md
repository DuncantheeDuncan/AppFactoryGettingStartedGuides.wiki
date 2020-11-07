# Git Commit

The `git commit` command is used to save your changes to the local repository. Note that you have to tell Git which changes you want to include in a commit before running the `git commit` command. This means that a file won't be automatically included in the next commit just because it was changed.

Let's make your first commit 
     
       $ git reset --soft HEAD~1 # incase you made any commits
       $ git commit -m "Added index.html, updated <h1> tag" 



If you are following you'd notice that I didn't mention that I also created a `style.css` file, in cases like this you still have a chance to fix that mistake(note you can also update commit that is already pushed to the remote but **it is not recommended** because there might be people who are working with your commit somewhere in the world)

# git commit --amend

The `git commit --amend` command allows you to change the most recent commit message. To change the message of the most recent commit that has not been pushed to the remote repository, commit it again using the `--amend` command What the command does is overwriting the most recent commit with the new one.

       $ git commit --amend -m "Added index.html, updated <h1> tag, added style.css file" # updating a commit
