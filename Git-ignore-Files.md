# Git Ignore

You can create a .gitignore file in your repository's root directory to tell Git which files and directories to ignore when you make a commit. To share the ignore rules with other users who clone the repository, commit the .gitignore file into your repository.

To add this .ignorefile type this on your terminal

    # Create a .gitignore file for your repository.
      $ touch .gitignore
      $ touch names.txt

There are files that you might want to ignore for example a file that has sensitive information like passwords or API tokens and more. Open the file you just created and add this line inside

    #  writing to the file
       names.txt  
 
If you want to ignore a file that is already checked in, you must un-track the file before you add a rule to ignore it. From your terminal, un-track the file.

    $ git rm --cached FILENAME 

Let Add the file you just created

    $ git add .ignore
    $ git commit -m "added ignore file"
    $ git push -u origin main

After you have successfully created and pushed the .ignore file any changes you make in names.txt will not be pushed to the repo.

