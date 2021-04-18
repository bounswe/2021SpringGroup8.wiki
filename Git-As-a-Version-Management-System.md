# About Version Control<sup>[1]</sup>
Version Control is a system in which the entire version history of the files are recorded. Therefore, one can revert the files to any previous version in case of a later noticed mistake or compare the changes on the file over time. These recordings are kept with the date and the modifier, so that it allows one to see who made things wrong and when. Hence when you use VCS, it provides that you do not lose your progress when a problem arises.

## Distributed Version Control Systems<sup>[2]</sup>
In a Distributed Version Control System, the entire repository, along with its full history, is mirrored on every users' device. This is a strong security measure since if a server malfunctions or even dies, the repository might be lost on this server but it can be restored from a client that has mirrored it. This feature provides that the system does not depend on a single server for backups and improves the ability to work offline.

![](https://git-scm.com/book/en/v2/images/distributed.png)

_Figure: Distributed version control_

# Git<sup>[3][4]</sup>
Git is a Distributed Version Control System (DVCS). It was created by Linus Torvalds in 2005 for development of the Linux kernel. It aims to provide speed, data integrity and distributed development. It uses command line and as a DVCS, it gives the option of swiftly reverting to previous versions and comparing the changes. It also optionally holds explanations for the changes that are made along with records of all the files in the repository.

## How To Use It?

First, one must have a local and a remote repository.
* **Local repository** : A local repository is a working directory on a local device. The content in this repository is also local and private to this device until pushed to the remote repository.
* **Remote repository**: Remote repository is a public directory that hosts websites, e.g., GitHub. A work in a local repository can be pushed to a remote directory using Git.

## Key Concepts
* **Commit**: When you make changes in your local repository and save them, new version is stored only in your local repository until it is sent to staging area and later to remote repository. This process is called commit. For more about commit, please check [this link](https://git-scm.com/docs/git-commit).
* **Checkout**: When content in the repository has been copied to the working directory.
* **SHA** (Secure Hash Algorithm) : An ID specific to and unique for each commit.
* **Branch**: When you take the file at a state and start to work on a copy of that state, such that the changes you make do not affect the state before branching, i.e. the main line.

## Basic Git Commands<sup>[5]</sup>

|Git task|Notes|Git commands|
|:----:|:-------:|:------:|
|Tell Git who you are|Configure the author name and email address to be used with your commits. Note that Git strips some characters (for example trailing periods) from user.name.|git config --global user.name "Sam Smith" git config --global user.email sam@example.com|
|Create a new local repository||git init|
|Check out a repository|Create a working copy of a local repository:|git clone /path/to/repository|
|Check out a repository|For a remote server, use:|git clone username@host:/path/to/repository|
|Add files|Add one or more files to staging (index):|git add <filename> git add *|
|Commit|Commit changes to head (but not yet to the remote repository):|git commit -m "Commit message"|
|Commit|Commit any files you've added with git add, and also commit any files you've changed since then:|git commit -a|
|Push|Send changes to the master branch of your remote repository:|git push origin master|
|Status|List the files you've changed and those you still need to add or commit:|git status|
|Connect to a remote repository|If you haven't connected your local repository to a remote server, add the server to be able to push to it:|git remote add origin <server>|
|Connect to a remote repository|List all currently configured remote repositories:|git remote -v|
|Branches|Create a new branch and switch to it:|git checkout -b <branchname>|
|Branches|Switch from one branch to another:|git checkout <branchname>|
|Branches|List all the branches in your repo, and also tell you what branch you're currently in:|git branch|
|Branches|Delete the feature branch:|git branch -d <branchname>|
|Branches|Push the branch to your remote repository, so others can use it:|git push origin <branchname>|
|Branches|Push all branches to your remote repository:|git push --all origin|
|Branches|Delete a branch on your remote repository:|git push origin :<branchname>|
|Update from the remote repository|Fetch and merge changes on the remote server to your working directory:|git pull|
|Update from the remote repository|To merge a different branch into your active branch:|git merge <branchname>|
|Update from the remote repository|View all the merge conflicts:|git diff|
|Update from the remote repository|View the conflicts against the base file:|git diff --base <filename>|
|Update from the remote repository|Preview changes, before merging:|git diff <sourcebranch> <targetbranch>|
|Update from the remote repository|After you have manually resolved any conflicts, you mark the changed file:|git add <filename>|
|Tags|You can use tagging to mark a significant changeset, such as a release:|git tag 1.0.0 <commitID>|
|Tags|CommitId is the leading characters of the changeset ID, up to 10, but must be unique. Get the ID using:|git log|
|Tags|Push all tags to remote repository:|git push --tags origin|
|Undo local changes|If you mess up, you can replace the changes in your working tree with the last content in head:|git checkout -- <filename>|
|Undo local changes|Changes already added to the index, as well as new files, will be kept.|git fetch origin|
|Undo local changes|Instead, to drop all your local changes and commits, fetch the latest history from the server and point your local master branch at it, do this:|git reset --hard origin/master|
|Search|Search the working directory for foo():|git grep "foo()"|

PS: This table is taken from the link [5] below.

References: 
1. https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control
2. https://en.wikipedia.org/wiki/Distributed_version_control
3. https://towardsdatascience.com/git-version-control-system-666a1ffd85d3
4. https://en.wikipedia.org/wiki/Git
5. https://confluence.atlassian.com/bitbucketserver/basic-git-commands-776639767.html 