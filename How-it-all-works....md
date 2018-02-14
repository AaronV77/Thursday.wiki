# What is an Operating System Shell?

In order to understand Thursday, you have to understand what a Shell is to begin with. So instead of trying to re-hash the definition of what a shell is here is a definition:

The shell is the outermost layer of the operating system. Shells incorporate a programming language to control processes and files, as well as to start and control other programs. The shell manages the interaction between you and the operating system by prompting you for input, interpreting that input for the operating system, and then handling any resulting output from the operating system.

For more information go to the website that I got it from: https://www.ibm.com/support/knowledgecenter/en/ssw_aix_71/com.ibm.aix.osdevice/shells.html

So like what the definition states, there are three main jobs for a Shell: take in user input, parse user input, and execute the parsed input. There are also sub jobs that the Shell needs to do in order to keep things tidy and neat, and they are process management, moving the shell in and out of directories, and be able to communicate errors to the user.

# So how does Thursday work?

So, from receiving user commands to getting feedback from the Shell is how I will explain how Thursday works. 

Starting at the main.cpp:

    In the program main Thursday is capturing the keystrokes coming from the keyboard and processing what the user has typed. This is also the location where I do the tab auto complete, process the up and down arrow key's for the command history, and the processing of left and right arrow key's for moving the cursor.

Within the class:

    In the Thursday class this is the main heart for this application. There are three methods within the class that I used to parse through the constructed string of keystrokes that comes from the main.cpp file. The string goes through the first method called Check_Input_Loop witch is making sure that single and double quotes, parentheses, curly braces, and brackets have an even number of each special character. This is done to keep the commands like: git commit -m "Making new updates to the repo", and keep the items between the quotes together as one token, and the same goes for the other special characters. 

    This method is also 




