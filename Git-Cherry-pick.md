# Git Cherry-pick

git cherry-pick is a powerful command that enables arbitrary Git commits to be picked by reference and appended to the current working `HEAD`. Cherry picking is the act of picking a commit from a branch and applying it to another. git cherry-pick can be useful for undoing changes.

	$ git cherry-pick <hash>

In order to see the commit hashes for your current branch, simply run the `git log` command with the `–oneline` option in order to make it more readable.

	$ git log --oneline

	45ab1a8 (HEAD -> branch2) added gitignore
	808b598 (branch) Initial commit

By default, the log command will display the commits from the history beginning until the top of your current branch.


If you want to see commits related to a specific branch, specify the branch name when running the `git log` command.

	$ git log --oneline master

	93ae442 (master) committed changes
	44ee0d4 added gitignore
	808b598 (branch) Initial commit

As you can see, one additional commit was displayed you can now use this hash in order to cherry-pick your commit.

	$ git cherry-pick 93ae442 

	[master 299a73d] added file
 	Date: Wed Nov 20 16:04:52 2019 -0500
 	1 file changed, 1 insertion(+)
 	create mode 100644 file.txt



## Cherry-pick multiple Git commits

In some cases, you may want to cherry-pick multiple commits at once.


	$ git cherry-pick A..B 

Note that using this command, the commit A will NOT be included into the cherry-pick.
In order to include the commit A, you can use this syntax


	$ git cherry-pick A^..B 

For example, back to the `master` branch, let’s try to cherry-pick two commits into the feature branch.

	$ git checkout master

	$ git log --oneline feature
	481981f (feature) file 4
	6653c90 file3

	$ git cherry-pick 6653c90^..481981f

	[master 04fbbcf] file3
 	Date: Wed Nov 20 16:20:23 2019 -0500
 	1 file changed, 1 insertion(+)
 	create mode 100644 file3
	[master f3ecc5a] file 4
 	Date: Wed Nov 20 16:20:36 2019 -0500
 	1 file changed, 1 insertion(+)
 	create mode 100644 file4

 	