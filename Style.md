### Style

This style section will describe how to make your code “look nice” and usable. Style is not only for whoever else may view your code but is also important when looking back over your code in the future. The core components of style that will be addressed in this section include:
* Consistent Indentation / Whitespace
* Code Modularity
* Error checking system calls / exceptions
* Memory management and file handling
* Other general style guidelines

## Consistent Indentation/Whitespace
Whitespace and indentation is part of every program you are likely to write. For some programming languages, whitespace can dictate the correctness of your program. While for others, your usage of whitespace may not directly impact the running of your code. However, whitespace and indentation are essential when it comes to readability. In addition, improper usage of whitespace may make it hard to discover bugs in less readable code. 

1. Decide on how many spaces (generally either 2 or 4) to use for code indentation and stick with it. Tabs render differently on different systems, which may make code harder to read.
2. Choose a coding environment/IDE (e.g. vim, emacs, Intellij, Sublime Text)
3. Modify chosen coding environment to autotomize consistent indentation and whitespace

If using Vim,
1. Type ```vim ~/.vimrc``` into chosen command line
2. For 4 space tabs: ```set tabstop=4 set shiftwidth=4 set softtabstop=4 set expandtab```
3. For 2 space tabs: ```set tabstop=2 set shiftwidth=2 set softtabstop=2 set expandtab```
4. Exit vim and type source ~/.vimrc to save the settings

If using emacs:
1. Modify the ```~/.emacs``` file,
2. Use only spaces: ```(setq-default indent-tabs-mode nil)```
3. For 4 space tabs: ```(setq-default tab-width 4) and (setq tab-width 4)```
4. For 2 space tabs: ```(setq-default tab-width 2) and (setq tab-width 2)```

If using Intellij:
1. Go to Preferences (⌘, on Mac)

[[https://github.com/rchlkm/good_coding_practices/blob/master/style/images/intellij1.png]]

2. Go to Editor->Code Style

[[https://github.com/rchlkm/good_coding_practices/blob/master/style/images/intellij2.png]]

3. Under “Code Style”, choose the desired language/file type (e.g. Java)

[[https://github.com/rchlkm/good_coding_practices/blob/master/style/images/intellij3.png]]

4. Go to Tabs and Indents

[[https://github.com/rchlkm/good_coding_practices/blob/master/style/images/intellij4.png]]

5. Specify desired number of spaces per tab in “Tab size” field

[[https://github.com/rchlkm/good_coding_practices/blob/master/style/images/intellij5.png]]



If using Sublime Text:
1. Go to “View”
2. Under the “Indentation” Section select “Indent with spaces”
3. Under the same section choose the desired tab width

[[https://github.com/rchlkm/good_coding_practices/blob/master/style/images/sublime1.png]]


## Code Modularity
You should strive to make your code as modular as possible. Code modularity reduces repeated code and increases code reusability, making it especially more useable for other users of your code.

1. Ensure code works as expected
2. Look through code at every function
3. Convince yourself of the function’s purpose
4. If the function is too complicated to explain or performs too many tasks, split up the function into several other functions and document

**NOTE**: do not excessively split up the code. Do what is practical and seems reasonable to you. A good idea is to speak with your peers or more experienced coders on whether certain functions should be split up or redesigned.

5. Now that the functions are simplified and concise, make sure that they do not perform the same task or have nearly identical code. If they do, consolidate these functions and function calls to as few as possible.
6. Ensure that code works as expected with those changes

## Error checking system calls / exceptions
When writing code, it’s important to also consider the failure to certain components of your code. System calls can fail in many different way. Error checking to these components will improve the robustness of your code and ease debugging when something actually goes wrong.

1. Find system calls your program makes (e.g. ```malloc, free, open, close, socket```, etc.).
2. For every system call in your code, see if there is any predefined failure condition/error checking.
3. If there is no checking, look up the returned error conditions for the system calls. This can either be done through a simple web search or directly from the command line using ```man system_command_name```.
4. Based on the returned error conditions, choose how to respond based on the usage of your code. Ask yourself if you want to close the program or keep it alive. Ask yourself who you want to notify and how to notify following a failure from a system call.
5. Add the corresponding behavior based on the returned error conditions
6. Ensure your code works as expected with these changes.

## Resource Handling
Many programs you may write will require the use of allocated memory and files. These finite resources are different than typical resources used by your program as overuse and/or improper management can lead to slowdowns and crashes.

**Memory Management**
1. Ensure your code runs as expected
2. Run ```valgrind --leak-check=yes program_name arg1 arg2``` to run your program with any other command line arguments
3. Read the output of valgrind and check for 
* Invalid writes to memory

[[https://github.com/rchlkm/good_coding_practices/blob/master/style/images/valgrind1.png]]

* Memory leaks

[[https://github.com/rchlkm/good_coding_practices/blob/master/style/images/valgrind2.png]]

4. Try to fix these invalid writes in the order they are reported by valgrind as later errors can be caused by earlier errors.
5. An output of “definitely lost” or “probably lost” indicates your program is leaking memory, requiring you to ensure you free all memory that is allocated.

**Freeing Allocated Memory**
1. Take note of every place in which memory is allocated (```malloc, calloc, realloc```). This can simply be done using your IDE’s search function.
2. Free allocated chunks by calling ```free(chunk_to_be_freed)``` only after your program finished using the allocated chunk
**NOTE**: data structures that have internal allocated chunks must free the inner chunks before freeing the data structure itself.
3. Ensure the code runs as expected
4. If running the modified code results segmentation faults, run either valgrind or debugging tools such as gdb to find the source of the invalid memory usage.

**File Handling**
1. Ensure your code runs as expected
2. Search your code for every file that is opened (search for “open” in ```.c``` files)
3. Make sure you provide the appropriate file permissions as in read-only files don’t have the flag for write included
4. For every file that is opened, check that there is a corresponding “close” operation. If not, close the file after the file is no longer used by typing ```C close(file_name)```
5. Ensure your code runs as expected.

## Other general style guidelines
There are countless other style guidelines that classes or companies follow. In this section, we provide some of the other most common style practices that should be kept in mind.

1. Remove “dead code” that is, remove any code that is not run when your program runs under normal or exceptional circumstances. This includes print/debugging statements nor should it include commented out code.
2. Values that are hardcoded into the code or “magic numbers”, make it hard to directly reason about the choice of the value. Also, “magic numbers” are harder to change as several places in the code may have this hardcoded value. Replace these “magic numbers” with a defined constant variable at the top of your source or header files.

```Java
for (int i = 0; i < 5; i++) {
    // Use card at position i.
}
```

The ```5``` above is fairly ambiguous since we don't know why a card's position is limited by 5. To clarify this, declare your number in a static final constant value.

```Java
private static final int HAND_SIZE = 5;

...

for (int i = 0; i < HAND_SIZE; i++) {
    // Use card at position i.
}
```

3. Lines should be of an appropriate length to ensure easy viewability and make it easier to print out code. Most consider lines over 80 characters to be too long. Line lengths can be easily checked by running ```wc -L file_to_be_checked.extension```
4. Choose good variable names and keep the style consistent. Variables should properly describe the value that is stored within them. Self-evident local variables do not have to be descriptive (e.g. looping variables for an array. When using variable names with more than one word, keep the format consistent as in either use only underscores (e.g. ```num_player_cards```) between words or capitalize between words (```numPlayerCards```).
5. Don’t make files too long. There is no good guideline to follow, but over 1,000 lines of code is too long for most projects. Break the code up into smaller files or make the code more modular.
