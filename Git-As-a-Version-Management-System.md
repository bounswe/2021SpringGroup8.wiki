# About Version Control
What is “version control”, and why should you care? Version control is a system that records changes to a file or set of files over time so that you can recall specific versions later. For the examples in this book, you will use software source code as the files being version controlled, though in reality you can do this with nearly any type of file on a computer.

If you are a graphic or web designer and want to keep every version of an image or layout (which you would most certainly want to), a Version Control System (VCS) is a very wise thing to use. It allows you to revert selected files back to a previous state, revert the entire project back to a previous state, compare changes over time, see who last modified something that might be causing a problem, who introduced an issue and when, and more. Using a VCS also generally means that if you screw things up or lose files, you can easily recover. In addition, you get all this for very little overhead.

## Local Version Control Systems
Many people’s version-control method of choice is to copy files into another directory (perhaps a time-stamped directory, if they’re clever). This approach is very common because it is so simple, but it is also incredibly error prone. It is easy to forget which directory you’re in and accidentally write to the wrong file or copy over files you don’t mean to.

To deal with this issue, programmers long ago developed local VCSs that had a simple database that kept all the changes to files under revision control.

![](https://git-scm.com/book/en/v2/images/local.png)

_Figure 1. Local version control_

One of the most popular VCS tools was a system called RCS, which is still distributed with many computers today. RCS works by keeping patch sets (that is, the differences between files) in a special format on disk; it can then re-create what any file looked like at any point in time by adding up all the patches.

## Centralized Version Control Systems
The next major issue that people encounter is that they need to collaborate with developers on other systems. To deal with this problem, Centralized Version Control Systems (CVCSs) were developed. These systems (such as CVS, Subversion, and Perforce) have a single server that contains all the versioned files, and a number of clients that check out files from that central place. For many years, this has been the standard for version control.

![](https://git-scm.com/book/en/v2/images/centralized.png)

_Figure 2. Centralized version control_

This setup offers many advantages, especially over local VCSs. For example, everyone knows to a certain degree what everyone else on the project is doing. Administrators have fine-grained control over who can do what, and it’s far easier to administer a CVCS than it is to deal with local databases on every client.

However, this setup also has some serious downsides. The most obvious is the single point of failure that the centralized server represents. If that server goes down for an hour, then during that hour nobody can collaborate at all or save versioned changes to anything they’re working on. If the hard disk the central database is on becomes corrupted, and proper backups haven’t been kept, you lose absolutely everything — the entire history of the project except whatever single snapshots people happen to have on their local machines. Local VCSs suffer from this same problem — whenever you have the entire history of the project in a single place, you risk losing everything.

## Distributed Version Control Systems
This is where Distributed Version Control Systems (DVCSs) step in. In a DVCS (such as Git, Mercurial, Bazaar or Darcs), clients don’t just check out the latest snapshot of the files; rather, they fully mirror the repository, including its full history. Thus, if any server dies, and these systems were collaborating via that server, any of the client repositories can be copied back up to the server to restore it. Every clone is really a full backup of all the data.

![](https://git-scm.com/book/en/v2/images/distributed.png)

_Figure 3. Distributed version control_

Furthermore, many of these systems deal pretty well with having several remote repositories they can work with, so you can collaborate with different groups of people in different ways simultaneously within the same project. This allows you to set up several types of workflows that aren’t possible in centralized systems, such as hierarchical models.

# Git
Git is a distributed version control system where each user can make changes to an entire repository on their system. It uses command line and with git it’s easy to undo changes back and forth with a precise explanation of the changes that are made. It has the ability of:
1. Keeping a track of the changes i.e. different versions of the same file.
2. It also keeps a record of all the files present in a project.
3. Comparing and analyzing different codes with a detailed explanation.

_Now you know why Git but how to use it?_

The basic steps to start working in a Git environment is to have a local repository and a remote repository.
**Local repository** : A local repository is a path or a directory created by you on a local computer that is working directory. You write your code in this repository which is private to you until you push it to the remote repository.
**Remote repository**: Remote repository is a public directory or is a public platform to host your websites such as Github, Bitbucket. Using Git, one could easily push a piece of code or an entire project to a remote directory.

## Key Concepts
Let’s try to understand some key terminologies over here:

1. **Version Control System**: Different versions of the codes are maintained in this tool. Also, called as source code manager.
2. **Commit**: When you make your changes, the changes should be saved in the local repository before it is being sent to staging area/staging Index and later remote repository. This saves your code into Git. If you want to know more about commit, please check this link [git commit](https://git-scm.com/docs/git-commit).
3. **Checkout**: When content in the repository has been copied to the working directory.
4. **SHA** (Secure Hash Algorithm) : A unique ID given to each commit.
5. **Branch**: When you diverge from the main line of development and continue to do work without messing with the main development line.

## Basic Git Commands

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


References: 

* https://confluence.atlassian.com/bitbucketserver/basic-git-commands-776639767.html 
* https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control 
* https://towardsdatascience.com/git-version-control-system-666a1ffd85d3 