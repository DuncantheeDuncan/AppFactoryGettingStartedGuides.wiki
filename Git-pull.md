# Git pull

The `git pull` command is used to fetch and download content from a remote repository and immediately update the local repository to match that content. This command is useful in two cases when you are working from different machines and push your changes to continue where you left off from another pc you will have to pull your changes from a remote repo, OR you had to make a quick change from GitHub say a README file for your online and local repo to match you will have to pull the changes.

Do the following:
- Go to [GitHub](https://github.com/)
- Locate your Hello-World repository
- Click on the index.html file
- Click the edit button and add this code

![edit button](https://duncantheeduncan.github.io/my-git-images/AppFactoryGettingStartedGuides/GettingStartedwithGit/edit_button.png)



```html
<div class="container">
   <div class="row">
      <div class="neons col-12">
         <h1><em>-Hello World-</em></h1>
      </div>
   </div>
</div>
```

- Add a commit message and commit directly to the master/main branch

![commit message](https://duncantheeduncan.github.io/my-git-images/AppFactoryGettingStartedGuides/GettingStartedwithGit/commit.png)

After that go back to your terminal local repo to pull the changes

     # To pull first, add any modified changes for standing
      $ git add .
     # set the commit to help later if you want to roll back
      $ git commit -m "pulling changes" # the commit message will not go to the online repo
      $ git pull

Give it a second the local repo will be updated and will contain the HTML tags that you added online. Run the index.html file.


