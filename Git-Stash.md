# Git Stash

git stash temporarily stashes changes you've made to your working copy so you can work on something else, and then come back and re-apply them later on. Stashing is handy if you need to quickly switch context and work on something else, but you're mid-way through a code change and aren't quite ready to commit.


## Stashing your work

The `git stash` command takes your uncommitted changes (both staged and unstaged), saves them away for later use, and then reverts them from your working copy.

	$ git status On branch master Changes to be committed: new file: style.css Changes not staged for commit: modified: index.html 
	$ git stash Saved working directory and index state WIP on master: 5002d47 our new homepage HEAD is now at 5002d47 our new homepage 
	$ git status On branch master nothing to commit, working tree clean


Note that the `stash` is `local` to your Git repository stashes are not transferred to the server when you push.


## Stashing untracked or ignored files

By default, running git stash will stash changes that have been added to your index (staged changes)
changes made to files that are currently tracked by Git (unstaged changes)
But it will not stash
new files in your working copy that have not yet been staged
files that have been ignored
So if we add a third file to our example above, but don't stage it (i.e. we don't run git add), git stash won't stash it.

	$ touch script.js 
	$ git status On branch master Changes to be committed: new file: style.css Changes not staged for commit: modified: index.html Untracked files: script.js 
	$ git stash Saved working directory and index state WIP on master: 5002d47 our new homepage HEAD is now at 5002d47 our new homepage 
	$ git status On branch master Untracked files: script.js

Adding the -u option (or --include-untracked) tells git stash to also stash your untracked files:

	$ git status On branch master Changes to be committed: new file: style.css Changes not staged for commit: modified: index.html Untracked files: script.js 
	$ git stash -u Saved working directory and index state WIP on master: 5002d47 our new homepage HEAD is now at 5002d47 our new homepage $ git status On branch master nothing to commit, working tree clean

You can include changes to ignored files as well by passing the -a option (or --all) when running git stash.



# Viewing stash diffs

	$ git stash show index.html | 1 + style.css | 3 +++ 2 files changed, 4 insertions(+)

Or pass the -p option (or --patch) to view the full diff of a stash

	$ git stash show -p diff --git a/style.css b/style.css new 

If you decide you no longer need a particular stash, you can delete it with git stash drop

	$ git stash drop stash@{1} Dropped stash@{1} (17e2697fd8251df6163117cb3d58c1f62a5e7cdb)

Or you can delete all of your stashes with

	$ git stash clear

	