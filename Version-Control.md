## What is Version Control?
Every developer should have a version control system in their development tool kit. Version control is a system that keeps track of changes to a set of files so that you can access a previous state at any time. Using version control is like having an insurance that will help you recover if you mess things up or lose files. 
 
This guide will help you understand why you should use version control and how to set it up. While there are many types of version control systems, this guide will focus on setting up Git, one of the more popular tools.

***

## A Bit about Git
Git is one type of the many version control systems. When using Git, your files will most likely be in one of these three main states:  
1. **Committed**​: data is safely stored in your local database
2. **Modified**:​ your files have been updated, but you have yet to commit them to your database
3. **Staged**:​ you have selected a modified file to be included into yohttps://github.com/rchlkm/good_coding_practices/wiki/_newur next commit action

A Git project has three main parts:
1. **Git directory**:​ where Git stores the metadata and database of the project (committed files)
2. **Working tree**:​ your current working copy of the project files (modified files)
3. **Staging area**:​ a list of files that will be part of your next commit (staged files)

The following diagram illustrates the three parts of a Git project:

![The working tree of Git](http://www.tigraine.at/wp-content/uploads/2010/09/image6.png)

This section will make more sense when you follow the tutorial [below](https://github.com/rchlkm/good_coding_practices/wiki/Version-Control#an-exercise-with-git).

***

## Installing Git
To install and use Git, you will want to be familiar with using a terminal interface. Check out our guide on [Terminal Basics](https://github.com/rchlkm/good_coding_practices/wiki/Terminal-Basics). 

If you already have Git installed, you should probably still check if you have the latest version.
 
### Installing on macOS
There are several ways to install Git. The easiest is using the Xcode Command Line Tools.
1. Open Terminal
2. `$ git --version`
3. If you don’t have it installed already, it will prompt you to install it.
For more information, refer to the [Git website](https://git-scm.com/download/mac).
 
### Installing on Windows
1.    Go to [https://git-scm.com/download/win](https://git-scm.com/download/win) and the download will start automatically
 
### Installing on Linux
 
**Using dnf** (for Fedora or other RPM-based distribution users, such as RHEL or CentOS)
`$ sudo dnf install git-all`
 
**Using apt** (for Debian-based distribution, such as Ubuntu)
`$ sudo apt install git-all`
For more options, refer to the [Git website](https://git-scm.com/download/linux).

***

## Configuring Git
1.    Here is a nice [cheat sheet](http://cheat.errtheblog.com/s/git) for additional help.
2.    Setup your git installation with your author information. That way, when you make a commit, you are "signing" it so other developers know who made the commit.
`git config --global user.email "your@email.address"`
**Note:** The quotations are important.
3.    (optional) If you installed locally, you can also configure your .gitconfig file to make output certain colors and handle other basic tasks.

***

## An Exercise with Git
The best way to get familiar with how Git works is playing around with it! Here is a tutorial designed for new users to interact with the following essential Git features:

I. Making your first commit
II. Diffing and Removing Files
III. Branching and Merging

### I. Making your first commit
1. Start by opening Terminal and creating a directory called 'git_exercise'. Switch into that directory and create a new git repository by typing:  `git init`

_Note_ -

2. Within your working directory, create an empty file called textfile.txt: `touch textfile.txt`

3. Now check that the file is untracked and needs sent to staging: `git status`

4. Add the file to the staging area: `git add textfile.txt`

_Tip_ - Hit thee tab key to autocomplete filenames and directories.

_Tip 2_ - `git add .` will stage all new files and changes

5. Type `git status` again and verify that the file is ready to commit.

6. Commit the files in staging to the repository: `git commit –m "adding textfile to project"`

_Tip_ - add descriptive commit messages using the –m flag! This will help you or your teammates what was accomplished in this particular commit.

7. Confirm the change by running `git status`. Double check the change by running `git log` to see the list of commits.

Compare your results with the following screenshot of a terminal:

![](https://github.com/rchlkm/good_coding_practices/blob/master/version_control/images/1init.png)

### II. Diffing and Removing Files

Now that we know how to set up a basic Git repository and add files to it, we need to know how to remove files and how to compare versions of the same file.

1. Remove the `texfile.txt` by typing: `git rm texfile.txt`. The file should be removed from your working directory.

2. Uh-oh. We didn't actually want to remove the file. Get the file back by using `checkout`. This will allow us to revert back to previous commit: `git checkout HEAD textfile.txt`

_Note_ - `HEAD` refers to the most recent commit. You can use the SHA value of any previous commit if you want to go to an older commit.

3. Open `textfile.txt` and add some text to it. Stage and commit the changes/

4. Use `git diff` to see what has changed: `git diff`.

![](https://github.com/rchlkm/good_coding_practices/blob/master/version_control/images/2diff.png)

### III. Branching and Merging
Branches are one of Git's most powerful features that helps you organize simultaneous development. Create new branches when you are experimenting with new ideas, working on various features, and debugging. Let's walkthrough a practice of using Git branches!

1. List all our current branches using: `git branch`

_Note_ - You should only see the `master` branch since we have not yet created any. The current (and only) branch is making with a `*`.

2. Create a new branch called "test": `git branch test`

3. Use `git branch` again to see that `test` has been created.

4. Switch to the `test` branch: `git checkout test`

_Tip_ - Use `checkout -b test` to create a new branch and immediately switch into it.

5. Add a new file called `textfile2.txt` and add the file to the repository.

![](https://github.com/rchlkm/good_coding_practices/blob/master/version_control/images/3branch.png)

6. Return to the `master` branch: `git checkout master`. You'll notice that `textfile.txt` has disappeared from your working directory!

7. Go back to the `test` branch. You'll notice that `textfile.txt` is back in your working directory.

8. Now that you've made all the changes to `textfile.txt`, you're ready to merge your updates to the `master` branch. Checkout to `master` and `merge`: `git merge test`

You should now see `textfile.txt` in your working directory because it has been added to the `master` branch.

![](https://github.com/rchlkm/good_coding_practices/blob/master/version_control/images/4merge.png)

### Recap

Through this Introductory Git Tutorial, you have learned how to use the following:

* `git init`

* `git status`

* `git add .`

* `git commit -m "descriptive message"`

* `git rm`

* `git branch`

* `git checkout branch_name`

There are obviously much more to Git, but this tutorial helped you learn the basics of Git. For additional help, refer to this [cheat sheet](http://cheat.errtheblog.com/s/git) or other online sites.

***

## Final Tips using Version Control

* **Commit as often as possible.** But, make sure that each commit has a single purpose. This will make it easier for you to locate the changes of a particular feature or bug that needs to be fixed. For example, if you fixed two different bugs, you should make two unique commits. This will make it easier for you (and your teammates) to go back to the problematic commits in the future if necessary. 

* **Write descriptive commit messages!** It really only takes a moment to write a meaningful message. The message should be targeted towards someone who is skimming through the version history to find a specific change. It should easy for a person to understand what changes were made in that commit. 

* **Test before you commit.** Ensure that your code well tested and will not break other parts of the project. Having tested code can save a lot of time for your other teammates who may pull your code only to realize that you edits are breaking their edits. 

* **Use branches.** Branches will help you avoid mixing up different lines of development.