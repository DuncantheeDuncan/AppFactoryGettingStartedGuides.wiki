# Git remote

Git remote is a common repository that all team members use to exchange their changes. In most cases, such a remote repository is stored on a code hosting service like GitHub or on an internal server. A remote typically does not provide a file tree of the project's current state.

Back to your cloned project, If you remember you cloned the repo from `https://github.com/DuncantheeDuncan/Hello-World` that means you cannot push up any changes you already made on your project because it is not connected to your GitHub account let check that

     # list the remote the repo is connected to
      git remote -v

     #Output
     # origin	https://github.com/DuncantheeDuncan/Hello-world (fetch)
     # origin	https://github.com/DuncantheeDuncan/Hello-world (push)

First, to successfully push to your newly created repo you have to remove the remote to my GitHub account.
`git remote rm` removes all references to the remote repository( **It does not remove the repository from the remote server**).




