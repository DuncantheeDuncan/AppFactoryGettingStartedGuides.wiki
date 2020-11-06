# Repository

## Creating a repo
To have a project you must have a folder that will contain your files, this 'folder' throughout is referred to as a **repo** or **repository**. Creating a repository for your project you will need to fire-up the terminal/CMD and type :

     # To Create a repo
     :~ $ mkdir project_name
     
    # Check repo
    :~ $ ls

That will give a list of folders (if any) inside the root folder

![working tree](https://duncantheeduncan.github.io/my-git-images/AppFactoryGettingStartedGuides/GettingStartedwithGit/ls.png)

    # To move to your project root folder
     :~$ cd project_name



## Initialising

Now that you successfully created your repo, you need to initialize it, that is because most other Git commands are not available outside of an initialized repository, so this is usually the first command you'll run in a new project. Let's create a new Git repository form your terminal by typing inside your project root folder

     :~ /your_project$  git init

     # output
       Initialized empty Git repository in /home/projects/your_project/.git/

Your folder is now recognized as a Repository by Git, That means you can execute almost all the git commands available.

## Cloning

**This is the [project](https://github.com/DuncantheeDuncan/Helow-world) you will be following throughout this guide**, you will copy the repo to your local machine you will achieve that by making use of the `clone` command. First, type this on your terminal

     # cloning 
     :~/Documents$ git clone https://github.com/DuncantheeDuncan/Helo-world.git 

     # navigating
     :~/Documents$ cd Hello-world # The name of the repo

     # output
     :~/Documets/Hello-world

#### viola!! you have yourself a repository and is ready to be worked on.

