# Adding tags in Git

## Tagging

This document will discuss the Git concept of tagging and the git tag command. Tags are refs that point to specific points in Git history. Tagging is generally used to capture a point in history that is used for a marked version release (i.e. v1.0.1). A tag is like a branch that doesn’t change. Unlike branches, tags, after being created, have no further history of commits.

## Creating a tag
 
`git tag ` Replace with a semantic identifier to the state of the repo at the time the tag is being created. A common pattern is to use version numbers like git tag v1.0.1 Git supports two different types of tags, annotated and lightweight tags. The previous example created a lightweight tag. `Lightweight tags` and `Annotated tags` differ in the amount of accompanying metadata they store. A best practice is to consider Annotated tags as public, and Lightweight tags as private. Annotated tags store extra meta data such as the tagger name, email, and date. This is important data for a public release. Lightweight tags are essential 'bookmarks' to a commit, they are just a name and a pointer to a commit, useful for creating quick links to relevant commits.



## Annotated Tags

Annotated tags are stored as full objects in the Git database. To reiterate, They store extra metadata such as the tagger name, email, and date. Similar to commits and commit messages Annotated tags to have a tagging message.

 
	$ git tag -a v1.0.1 

Executing this command will create a new annotated tag identified with v1.0.1 The command will then open up the configured default text editor to prompt for further metadata input.

 
	$ git tag -a v1.0.1 -m "my version 1.0.1" 

Executing this command is similar to the previous invocation, however, this version of the command is passed the -m option and a message. This is a convenience method similar to git commit -m that will immediately create a new tag.


## Checking Out Tags

You can view the state of the repo at a tag by using the git checkout command.

 
	$ git checkout v1.0.1

The above command will checkout the v1.0.1 tag. This puts the repo in a detached HEAD state. This means any changes made will not update the tag. They will create a new detached commit. This new detached commit will not be part of any branch and will only be reachable directly by the commits' SHA hash. Therefore it is a best practice to create a new branch anytime you're making changes in a detached HEAD state.



## Deleting Tags

Deleting tags is a straightforward operation. Passing the -d option and a tag identifier to the git tag will delete the identified tag.

	$ git tag v1 v2 v3 
	$ git tag -d v1 
	$ git tag v2 v3 
	
In this example git tag is executed to display a list of tags showing v1, v2, v3, Then git tag -d v1 is executed which deletes the v1 tag.
