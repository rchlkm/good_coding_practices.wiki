# Design Documents

Design documents outline the logical structure as well as the inner dependency of a program. Well written design documents provide those who are writing code a clear instruction in all stages during their code development and it also help a group of programmers collaborate efficiently. Design documents have different way of presentation in different situations; however, in most situations, they consist at least these three parts: background information, proposed solution and timeline & milestones. 

This section provides detailed instructions on how to write these three parts expressively and concisely. 

# Background Information

After deciding the thesis and goal of the project, the first thing you have to do before starting to write the design document is to do a thorough research on the background information related to the thesis. It is important to consider of the following: 

* What is the significance of your project?
  - What is the purpose of this project? Are you finishing the homework or providing a solution to a real world problem?
  - How does your project attain the purpose successfully? 

* What can you learn from others’ papers or code?
  - How can your project reform and elevate former people’s work?
* Are there any potential problems? If the answer is yes, how do you prevent them?
  - Do you have any technical concerns ? (e.g.no available framework for you to work on) Or do you have any real-world concerns? (e.g. insufficient funds)
  - What is the difficulties to prevent or solve these problems?

Then, put all the above information together and organize them in the order above.

# Proposed Solution

In the design document, you have to provide thoughts about how to implement your project. This part normally includes three components: text descriptions, graphs and tables. They cooperatively provide a delicate sketch of your project. In most of the situations, you should follow the steps below:

1. Think about the general components of your project, divide it into small parts and figure out the relationship between them. 
1. Write a clear description for each part of your project; also, be sure to include some general ideas on how to implement these parts in the description. 
1. Following the description, discuss the relationship between this part and other parts and identify available outside models or frameworks that may be useful during the implementation.
1. After finishing the text, draw a graph simply showing each component in your project. Then, gradually improve your graph by defining their relationships and adding sub-components. 
**Below shows how to improve a simple graph**:  

![simple graph](https://github.com/rchlkm/good_coding_practices/blob/master/documentation/images/raw_coding_best_practice.png) . 

-----------------------------------------------------------------

![improved graph](https://github.com/rchlkm/good_coding_practices/blob/master/documentation/images/coding_best_practice.png) .

 
5. In addition to the main graph, draw graphs that specify the interactions between two or more components and interactions between components and users. These graphs define the way your program operates. 

![interaction](https://github.com/rchlkm/good_coding_practices/blob/master/documentation/images/Interaction%20Move.png) .

6. Finally, use tables to add details about your implementation. (e.g. variable names, api formats .etc)


| variable_name    | type          | description                                           |
| :--------------: | :-------------: | :-----------------------------------------------------: |
| player1/player2  | struct Player | Store the player information and their current state. |
| board            | array         | Represent the current state of the board              |
| ...              | ...           | ...                                                   |


# Timeline & Milestones
It is also quite important for you to make an overall timeline in the design document to help you track the development of your project. Try to set up milestones for the team or yourself to make sure that you are in a right direction. It is important to consider the following:
* How long will it take for each stage of your development?
* How do you want to split your developing process into different stages? Simply divided it by part or you want to simultaneously work on each component with your team.
* Is there any restrictions or dependency issues in your project that may prolong the developing period?
* What is the most efficient and reasonable order of these stages? What is the priority of each of the task?
Below is an sample Timeline & Milestone table:

# Comments
People usually write comments in their code to make it more formal and readable. Typically, you should write file-header comments to give an overall description of the code. This kind of comment helps reader understand the general purpose of the code and some of its development background. 

Beyond the file header comments, you should also write comments inside your code. During your development process, these comments often serve as a memo because they help to record the additional information to the code implementation. For instance, you can write an alternative implementation idea as a comment so that if sometime in the future you find your previous implementation is problematic, you can try this alternative idea.

Moreover, after you finish your code, you should delete these temporary comments (comment you write for yourself) and the rest comments should serve to help code readers understand your code better -- this is especially helpful during team collaboration or code review process. This section will discuss these three different types of comments in detail.

# File Header Comments 
File Header Comments usually consist the following parts:

### Metadata
Metadata includes names of creators and editors of the code, the documentation about how to use the program and name of the software license for this program file. Etc. The information helps the potential code contributor to improve current version of the code. 

### Resource Inclusion
You should tell readers codes or models you are applying in your code to avoid any copyright issues. 

### Code Description
You should describe your code briefly at the beginning in your file so that readers will get an overall understanding on your code. This part is often necessary for files that are released in public.

### Algorithm Description
You do not need to write algorithm description in all situations. Algorithm description need to be included only if your code’s purpose is to show one or a few algorithms. It is important to let the readers know some reasoning process behind your code.

===================================================================
**Here is an example of file-header comment from [https://github.com/tensorflow/hub/blob/master/examples/image_retraining/retrain.py](https://github.com/tensorflow/hub/blob/master/examples/image_retraining/retrain.py)**:
```python
"Metadata & Resource Inclusion"
# =================================================================
# Copyright 2015 The TensorFlow Authors. All Rights Reserved.
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND......

"Code & Algorithm Description"
# =================================================================
# Simple transfer learning with image modules from TensorFlow Hub.
# This example shows how to train an image classifier based on any
# TensorFlow Hub module that computes image feature vectors. By default,
#......

```


# Temporary comments
Comments during development usually consist of two different kinds: 
- Planning and reviewing comments.
- Comments for debugging. 

You should follow the steps below to make sure that each of these two kinds of comment work nicely.

## Planning and Reviewing
1. Before you start to write logically complex code or when you get stuck, think about the logic behind the code rather than the code itself, organize your idea and write down it in your file. 
```python
# listMax: find the largest element in a list of integers.
def listMax(l):
    # Define a variable to store the current largest elements in the already visited part of the list.
    # Loop through the list and update the variable accordingly. 
    # return the variable
    return -1
```
2. Make your language more concise by deleting some easy to implement part in your text; at the same time, implement some easy part of your code.
```python
# listMax: find the largest element in a list of integers.
def listMax(l):
    # Define a variable to store the current largest elements in the already visited part of the list.
    curMax = l[0]
    # Loop through the list and update the variable accordingly. 

    return curMax
```
3. Replace some part of your text by pseudocode if applicable.
```python
# listMax: find the largest element in a list of integers.
def listMax(l):
    # Define a variable to store the current largest elements in the already visited part of the list.
    curMax = l[0]
    # Loop through the list and update the variable accordingly.
    """
    for num in l: curMax = max(num, curMax)
    """
    return curMax
```
4. Organize your comment and add "TODO" list in your code for future reference.
```python
# listMax: find the largest element in a list of integers.
def listMax(l):
    curMax = l[0]
    # TODO: implement max function
    """
    for num in l: curMax = max(num, curMax)
    """
    return curMax
```

## Debugging
During your debugging process, it is important to write comments to record some important information or simply comment out a code snippet so that it will not be executed in the final program. Normally you should follow these steps:
1. Execute your program and find out the part that seems to be the most tricky and the most likely to be buggy; comment out this part and execute your program again.
**Here is a buggy python code that aims to find the largest element in a list, with the help of debugging information, we choose to comment out the seemingly buggy line:**
```python
def listMax(l):
    for i in range(len(l)):
         # if l[i]>=l[i+1]:
        l[i+1] = l[i]
    return l[-1]

listMax([1,2,3])
======================================================
"""
Traceback (most recent call last):
  File "listMax.py", line 7, in <module> 
      listMax([1,2,3])
  File "listMax.py", line 3, in listMax 
      if l[i]>=l[i+1]:
  IndexError: list index out of range
"""
```
2. Resolve bugs in the rest part of your code, then start put more lines of code into your executable part. Recursively reduce the “commend out” part of code. **For the above example, we can locate that problem is the index "i+1" and we can solve it accordingly.**
1. If the bug cannot be resolved, write down your debugging process or relevant ideas for future reference.


## Common Comments
All the comments beyond the file header comments that are left for readers are common comments. These comments should serve for all kinds of readers, including beginners, code reviewers, or potential code contributors. In most conditions, they describe the code and the algorithm you use. You should follow these steps to write well-organized and expressive comments:

1. Divide your code into several major parts and write comments at the beginning of each part of your code to outline your code’s operating process. 

1. For the core part of your code, add comments to describe important variables and some details of algorithms you use. Here is an example below:

```C
void merge(int arr[], int l, int m, int r)
{
    ...  
    /* create temp arrays */
    int L[n1], R[n2];
  
    /* Copy data to temp arrays L[] and R[] */
    for (i = 0; i < n1; i++) {
        /* Work here. */
    } 
  
    /* Merge the temp arrays back into arr[l..r]*/
    int i = 0; // Initial index of first subarray
    int j = 0; // Initial index of second subarray
    int k = l; // Initial index of merged subarray
    while (i < n1 && j < n2) {
        /* Work here. */
    } 
```

3. Finally, read through your code by yourself or other people and find out if there still exist some blocks of code that are confusing. Add additional comments to prevent these confusing code blocks.
