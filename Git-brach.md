# Git branch

Git branches are effectively a pointer to a snapshot of your changes. Instead of copying files from directory to directory, Git stores a branch as a reference to a commit.

you're going to create a new branch to save your work on

    # List branches
      $ git branch
    # Create a new branch
      $ git branch add_light_effect
    # Navigate between the branches created
      $ git checkout add_light_effect

Now you will have to make some changes to your repo, open the style.css file and paste this code on the first line

```css
@import url('https://fonts.googleapis.com/css?family=Codystar:300&display=swap');

```



    # check status
      $ git status
    # add for staging
      $ git add style.css
    # commit your work
      $ git commit -m "added a new branch, created new feature for bulb display"
    # push to your remote repo 
      $ git push -u origin  add_light_effect # note the branch its no longer main/master 

Now `add_light_effect` branch contains work that master/main does not have.

