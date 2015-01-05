An introduction to working with git and GitHub for CX Devs
==========================================================


## Configuring and using GitHub on CX projects

Before you start working with Git on your project, it's important that you understand the way the CX works with GitHub. [Git Branching](http://nvie.com/posts/a-successful-git-branching-model/) is a fantastic introduction to GitHub Branching.

_Note: Use git-flow to make it easier to follow these rules._

### Your project should then take the following git structure:

#### Branching

- master = This is your release branch, code is merged from all other branches into this one. Each release is tagged (more on this below).

Note: the GUI is an exception with only the core CX team available to make master releases.

- dev = As the name says this is a development branch, whilst the project is in flight for a particular piece this is where all of the merging should be done for testing.

- Feature branches = merge into dev only, provide a descriptive name that's related 

- Hot fix branches = merge into dev only, provide a description of the fix you're making

#### Committing & pushing

- All of your commit messages need to be descriptive of the task you're currently working on.

#### Tagging 

- It's good practise to use tags. We require all releases to be prefixed with a "v" eg "v1.0.9". Once the branch has been tagged you can release it saving a snapshot of it in the commit history. Tags will make it easier for you to see diffs between releases.