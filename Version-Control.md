# Version Control
Every developer should have a version control system in their development tool kit. Version control is a system that keeps track of changes to a set of files so that you can access a previous state at any time. Using version control is like having an insurance that will help you recover if you mess things up or lose files. 
 
This guide will help you understand why you should use version control and how to set it up. While there are many types of version control systems, this guide will focus on setting up Git, one of the more popular tools.

***

## Installing Git
To install Git, you will want to be familiar with using a terminal interface. Check out our guide on [Terminal Basics](https://github.com/rchlkm/good_coding_practices/wiki/Terminal-Basics). 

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
 
**Using dnf**(for Fedora or other RPM-based distribution users, such as RHEL or CentOS)
`$ sudo dnf install git-all`
 
**Using apt**(for Debian-based distribution, such as Ubuntu)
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
The best way to get familiar with how Git works is playing around with it! Here is a tutorial designed for new users to interact with essential Git features. 

### Making your first commit
1. Start by opening Terminal and creating a directory called 'git_exercise'. Switch into that directory and create a new git repository by typing:  
`git init`

To save files to a Git repo (shorthand for repository), we need to understand that Git works in a two-step process. First, we send files from our working directory to a staging level. Once we have a collection of related files in staging we want to save to the repo, we 'commit' those files along with a useful message explaining what was committed. Later if we ever want a file or set of files back from the repository, we can do so using the 'checkout' process. The diagram below summarizes this process:
![The working tree of Git](http://www.tigraine.at/wp-content/uploads/2010/09/image6.png)

2. Within your working directory, create an empty file called textfile.txt: 

`touch textfile.txt`


3. Now check that the file is untracked and needs sent to staging: 

`git status`


4. Add the file to the staging area: 

`git add textfile.txt`

**Tip** - Hit thee tab key to autocomplete filenames and directories.

**Tip 2** - `git add .` will stage all new files and changes


5. Type `git status` again and verify that the file is ready to commit.


6. Commit the files in staging to the repository:    

`git commit –m "adding textfile to project"`

**Tip** - add descriptive commit messages using the –m flag! This will help you or your teammates what was accomplished in this particular commit.


7. Confirm the change by running `git status`. Double check the change by running `git log` to see the list of commits.

Compare your results with the following screenshot of a terminal:
[image]