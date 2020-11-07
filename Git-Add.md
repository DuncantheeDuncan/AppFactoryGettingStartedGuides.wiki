# Git Add

The `git add` command adds a change in the working directory to the staging area. It tells Git that you want to include updates to a particular file in the next commit. However, git add doesn't really affect the repository in any significant way—changes are not actually recorded until you run `git commit`.

Now that you have the repo, you can open it up with your favorite IDE (**note this is not a coding exercise that means you will be copying and pasting code**) and create a file named `index.hmtl` and paste this code in it.

```html
<!DOCTYPE html>
<html>
<head>
	<title>Getting Started with Git Guide</title>
	<style type="text/css">
		
		.neons {
			margin-top: 10rem;
			text-align: center;
		}

		.neons h1 {
			font-size: 9rem;
			text-align: center;
			font-weight: bold;
			-webkit-animation: glow 2s ease-in-out infinite alternate;
			-moz-animation: glow 2s ease-in-out infinite alternate;
			animation: glow 2s ease-in-out infinite alternate;
		}

		@-webkit-keyframes glow {
			from {
				color: #fff;
				text-shadow: 0 0 10px #00fff2, 0 0 20px #00fff2, 0 0 30px #00fff2, 0 0 40px #00fff2, 0 0 50px #00fff2, 0 0 60px #00fff2, 0 0 70px #00fff2, 0 0 90px #00fff2;
			}

			to {
				color: gray;
				text-shadow: 0 0 20px #00fff2, 0 0 30px #00fff2, 0 0 40px #00fff2, 0 0 50px #00fff2, 0 0 60px #00fff2, 0 0 70px #00fff2, 0 0 80px #00fff2, 0 1 90px #00fff2;
			}
		}
	</style>
</head>
<body>
<h1>- Hello World -</h1>
</body>
</html>
```

Now we can use the `git add` command but before we do that let first see if there are any changes in our repo:

     # checking the state of the repo
    :~/Documents/Hello-world$ git status

    #Output
    #  Untracked files:
    # (use "git add <file>..." to include in what will be committed)
    #	  index.html
    #
    # nothing added to commit but untracked files present (use "git add" to track)

If you get anything like that, you're on a good track :+1: 

Let's add the changes that you see from your terminal

     # getting it ready to be staged
     :~/Documents/Hello-world$ git add index.hmtl  
     # run this command again  `git status` you should get different output.

I know you might be asking yourself this question 'what if there are 14 more files from different folders within the project that needs to be added?' worry no more, Inside the folder create a new file named `style.css` and in your HTML file add this `<em></em>` to your tags

```html
<h1><em>- Hello World -<em></h1>
```
      # check the state of your repo
     :~/Documents/Hello-world$ git status
     # Output
     # On branch master
     # Your branch is up to date with 'origin/master'.

     # Changes to be committed:
     #	new file:   index.html

    # Changes are not staged for commit:
    #	modified:  index.html

    # Untracked files:
    #	style.css <-- this is the file you just created 

Now that `index.html` has been modified and there is a new file created `style.css`  in order to commit these new changes you will need to add these files. **Do you still remember your question?**
     
The short cut to add all changes to be ready to be staged is `git add .` notice the period `(.)` at the end 

     :~/Documents/Hello-world$ git add .
               OR
     :~/Documents/Hello-world$ git add index.html style.css

if the modified files are in separate folders

     :~/Documents/Hello-world$ git add htmlFolder/index.html  cssFolder/style.css # <folder><file>

what if there are 14 more files from different folders within the project that needs to be added now I'm asking you which one will you use:confused:?

     





