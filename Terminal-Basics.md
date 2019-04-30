# Introduction

Almost every computer science course at Carnegie Mellon involves using a terminal interface. A **terminal interface** is a text-based program that gives users greater control over files and resources. Many programs can only be used or interacted with via text inputs.

**Note: for Windows machines, Command Prompt is synonymous with terminal.** However, commands are different, so we will be walking through basics **in Mac OS/Linux/Unix-like systems only.** For a walkthrough on Command Prompt, check out Princeton CS's tutorial [here](https://www.cs.princeton.edu/courses/archive/spr05/cos126/cmd-prompt.html).

# Definitions

### Knowing these terms will be helpful for both the following tutorial and following sections.

* A **prompt** is the line in which the user types in commands. When following along with tutorials, typing into a prompt is indicated by a `$`.

* A **filesystem** is a representation of both the files and folders present on a computer. This is often represented as nested folders: consider, for instance, a `School` folder that contains a folder called `76-270` for that class's assignments.

* A **directory** is a folder: both can be used interchangeably.

* The **working directory** is the directory that you are currently inside of.

* The **parent directory** is the directory that contains your working directory.

* A **child directory** is a directory contained inside of your working directory.

# Tutorial

### This section will walk you through the basics required to navigate your computer's filesystem through terminal. 

**1. On your computer, open "Terminal."** This should open up a new window that prompts user input.

**2. Type `$ ls` into your prompt.** 

* **Remember:** all example terminal prompts begin with `$`. **Do not type this part in!**

* Your terminal should now print out some information, corresponding to files and folders contained in your current folder.** Based on your terminal configuration, any colored item corresponds to a folder while uncolored items refer to files. 

* There are another two "pseudo-files" in every directory: `.` and `..`. `.` corresponds to your **current folder**, and `..` corresponds to your **encapsulating folder**, or the folder that contains your current folder.

**3. Type `$ mkdir foo` into your prompt.**

* This creates a new folder called `foo` located inside of your current working folder.

**4. Type `$ cd foo` into your prompt.**

* `cd` stands for **change directory.** By typing this in, you are changing your current directory to the directory that you provided: in this case, `foo`.

**5. Type `$ touch bar.txt` into your prompt.**

* `touch` creates a file and places it in your current working directory.

**6. Confirm that you created the file by typing `$ ls` into your prompt.**

* In doing this, `ls` should now print out `bar.txt`.

**7. To go back to the parent directory, type `$ cd ..` into your prompt.**
