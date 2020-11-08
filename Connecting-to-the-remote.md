# Git remote

Git remote is a common repository that all team members use to exchange their changes. In most cases, such a remote repository is stored on a code hosting service like GitHub or on an internal server. A remote typically does not provide a file tree of the project's current state.

Back to your cloned project, If you remember you cloned the repo from `https://github.com/DuncantheeDuncan/Hello-World` that means you cannot push up any changes you already made on your project because it is not connected to your GitHub account let check that

     # list the remote the repo is connected to
       git remote -v

     # Output
     # origin	https://github.com/DuncantheeDuncan/Hello-world (fetch)
     # origin	https://github.com/DuncantheeDuncan/Hello-world (push)

First, to successfully push to your newly created repo you have to remove the remote to my GitHub account.
`git remote rm` removes all references to the remote repository( **It does not remove the repository from the remote server**).

    # Removing the remote do not forget to specify the origin
      git remote rm origin

All set what you need to do now is: 
- Go to [GitHub to create a new repo](https://github.com/new) 
- Name it as `hello-world-guide`
- Make it public
- [x] Check the README files 


      # Now you must add your GitHub remote
        git remote add origin https://github.com/your-GitHub-username/hello-world-guide.git
      # Name the branch to main
        git branch -M main
      # Push to your repo and follow the prompt after that
        git push -u origin main

If your GitHub `username` and  `password` are correct then you have successfully pushed your first repo. **You can read more [here](https://www.zdnet.com/article/github-to-replace-master-with-main-starting-next-month/)**  Why the sudden change from `master` to `main`

    



