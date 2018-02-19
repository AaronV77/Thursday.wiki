
**Thursday()**<br/>
The constructor is just setting up all the variables and getting
the basic information of the current process. So we load all the basic
identifiers and get the current path that the shell is in, and create 
the other paths for the other directories that Thursday loads information
from.

**~Thursday()**<br/>
Clean up the system vectors and that's it.

**void Basic_Command_Parse_Loop(std::vector<std::string>incoming_commands, char * envp[])**<br/>
This method takes the arguments that were put together from the 
Check_Input_Loop and see if any of the arguments belong to Thursdays
library of commands. How this method works is by looping through the
arguments, check to see any of them are ours, and once we find a 
semicolon or the last argument, we send the commands to the next phase
in the command parser. There is also a check to see if the Thursday
command switch is on or off. If off, then all commands go to the 
exec, and if on they get executed on our end.

**voidCheck_Input_Loop(std::string incoming_input, char * envp[])**<br/>
This method does a lot for the system and is going to be hard to explain in one short paragraph.
The overview for this method is that it takes an incoming string and checks for errors in the input, if
there are no errors it either passes it along to the next method for parsing. Some of the things that this
method checks for is the correct number of these characters ", ', ), (, {, }, [, ], and to make sure that there
are not more than one operator next to one another. Lastly this method is also tokening up the string as
well. How this method works is by looping through the incoming string character by character, and checking 
for the following characters ", ', ), (, {, }, [, ], >, <, and |. For the first nine characters we are only checking
for them if we have not already found one of the others. With these nine characters if I have found one of 
them, then I am adding the characters to a string to keep everything together until I find that special 
character again. I do something special with these ), (, {, }, [, ], characters and that is make sure that 
I have not refound the same starting character once I already have. Right now I can only find one set of these
characters at this time. I am also checking for ampersands and making sure that there is not more than one of
them in a section of input. I do this by making keeping track of how many arguments / commands that I've found
and if I find an ampersand on the first argument then we are fine, else we display an error. How I am checking for
operators next to each other is by checking after a space is found to make sure that it is not another operator. 
Now this ">>" is allowable so I just ignore the standard out operator, but I use two sets of flags to get this 
task accomplished. In the middle of this algorithm is where I add the character we are currently looking at, if
one of the special containers ), (, {, }, [, ], was found then I just add to that string or to the token string.
There is also the option of skipping the character if I had to add it to a string some where previously in the 
algorithm. Next I am checking for spaces, semicolons, or the last character in the string. If a space is found
then we have to add it to the vector, but we check for ampersands, if we have an operator that we can accept, and
make sure that there is not another operator found after the space. How I check for operators next to each other is
once I find an operator that I can accept, and process a space, I set another flag that. If I find another space, 
I check to see if that flag is set and if I have found another operator some where within that incoming token. If I
find it then there is an error. Lastly if I find a semicolon or the last character then I make sure to check to make
sure that all special characters boolean values are all false, then I do relatively the same thing I do when I find
a space. I check for ampersands and operators, the only thing that I don't check / do is make sure that there is another
not another operating coming next because a semicolon is the reset. If  I find another operator after the semicolon its 
fine, and if I'm on the last character then who cares. If an operator was found then we send the vector to the 
Operator_Command_Parse_Loop method, and if not then we go to the Basic_Command_Parse_Loop method.

**void ColorChange(std::string sentence, int signal)**<br/>
This method controls what color to pick for the output. Error 
statements get a red color, and warnings get a yellow color. If the 
color is turned off then I print normally, or print with a newline. 

**void ColorSwitch(bool signal)**<br/>
This method sets all the color values and resets all the values when the color is turned off. 

**void CompressAndDecompress(int Number, std::string argument)**<br/>
This method will compress and decompress files that only have the
tgz extensions . How this is done is by getting all the required arguments
to give to exec to either uncompress or decompress. If it does not have
the tgz extensions  then I just ignore and move on.

**void CopyAndMoveFiles(std::string itemsBeingMoved, std::string destinationPath, bool functionSwitch)**<br/>
This method is for the mv and cp commands. How this method 
works is by checking to see if the user is trying to move a symbolic
link or a directory. I use the lstat function call to get this done.
If the incoming boolean variable is false we will do the cp command,
else we will do the mv command. The cp commands needs the -R option if 
we are trying to copy a directory to a new location, and the mv does not need it. 

**std::string Cryptography(int number, int key, std::string message)**<br/>
This method will either encrypt, or decrypt a message that is 
given by the user. Now this is just a basic encryption for a given 
message. How this method works is by looping through the incoming 
string, convert the letter to a number, check to see if it is not a 
space, if we are encrypting then we add the key to the number. If 
the number exceeds the top end of 126 we take the remainder and 
change it to the equivalent of the low end. The same is for the
decryption. Lastly this method can only decrpyt and encrypt 
messages using the same type of algorithm.

**void DebugSwitch(bool signal)**<br/>
This method just turns the debug statements on and off.

**void DirectoryChange(std::string desiredPath, bool debugPrintSwitch)**<br/>
This method will move the system in and out of directories. How
this method works is by checking to make sure that we are not already 
in the same directory and that the incoming directory change is not empty.
If it is either one of these errors then we print out some errors, else
we try to change the to the desired directory. If there is an error 
with the directory change then we print out and error and don't update
anything. If there was not an error, then we save the current path that 
we were just in for the back command, and update the new current path.

**void DirectoryDelete(std::string dirname)**<br/>
This method will delete a file or folder. If the folder has items
in it, then it will recursively delete them as well. How this method 
works is by getting all the contents of the current directory, check 
to see if the vector is empty, if so delete the folder, else loop
through the contents. If there was an error get the information on a file 
then print an error, else check to see if we are looking at a directory.
If we are looking at a directory and not the "." and ".." folders, then
we go into the directory, else if it is not a directory we delete the 
file. Once done looping we delete the folder, and back track if we are
recursively deleting.

**void DisplayDirectories(std::string lsArgument, std::string pathName)**<br/>
This method is used to get the contents of a directory and print
the files. There are only three options that this program can do is the
-all, -l, and normal. The -all will print all the directories in the 
system, the -l option gives more information about the files, and lastly
the normal option just gives you the files in the directory that you want
it from. How this method works is by getting the contents of the directory,
then loop through the contents and check to see what each file is, and
save it to a specific vector. Then we sort each vector, and check to see
if the -l option was given. If we did an ls on the current directory then
we get the file information and print, else we build the absolute path,
then get the file information and print. This option will print everything
in one column. Then the next option is the normal one, we check to see if 
the screen size is big enough to have the files printed in four columns
or if we need to print everything in one column. If the screen is big
enough then we need to grab a file from each vector and make sure that 
we are not over indexing each one. We save the file and print everything 
in four columns if there is anything to print. If the screen is not big
enough then we print everything in one column. 

**void EnvironmentUtilites(int Number, std::string variable, std::string variableValue)**<br/>
This method is used to add, remove, print all, and retrieve
environment variables. The method is setup in this order, the first 
one will unset a environment variable (unsetenv), the second will add 
one (setenv), the third will display it (getenv), and the last one will 
print all the variables (printenv). How this method works is by using
our Environment vector for checking to see what the system has, in 
order to remove, set, get, and print all.

**int ExecuteFile(std::string incomingCommand, std::vector<std::string> arguments)**<br/>
This method is for executing system level commands that Thursday
cannot process. How this method work is by looping through the arguments
and putting them into a char pointer array, then null terminating it.
Next we get the binary location of the incoming command, then we fork
and exec the command with its arguments and current environment. Then 
we wait for the command, and clean up our array of pointers. This 
method was last updated on 2/18/2018.

**void Exec_Redirection(std::string standard_in_file, bool standard_out_append, std::string standard_out_file,
bool standard_error_append, std::string standard_error_file, std::vector<std::string> commands, char * envp[])**<br/>
This method is for executing system level commands that Thursday
cannot process. How this method work is by looping through the arguments
and putting them into a char pointer array, then null terminating it.
Next we get the binary location of the incoming command, then we fork
and exec the command with its arguments and current environment. Then 
we wait for the command, and clean up our array of pointers. The main
difference about this method is that it can redirect all of the standard
output, input, and errors to files, while also be able to append to the 
standard out and error files. 

**std::string FileChecker(std::string argument, int signal)**<br/>	
This method checks to see if a file is located any where in the
path vector, or if the file even exists. How this method works for the
first option is by taking a token of that path from the path vector, and 
building an absolute path. Then running the absolute path through the 
function call access, which checks to see if we have permission to work
on the file. If it comes back with an error then the file doesn't exist, 
else it does. For the second option, we take the incoming string "file", 
and check to see if it is a directory, regular file, symbolic file, and
executable file. If it is then we know it is an actual file, else for 
either option, if nothing was found then we return an empty string from
the method.

**std::vector<std::string> FileLoader(std::vector<std::string> incomingVector, std::string fileName, int signal)**<br/>
This method looks up a command that the user is trying to get
more information on. The command can be for Thursday specific or Linux 
specific. How this method works is by creating an absolute path for 
the file, looping through the file, and looking for the command that 
the user wants to look up. Once found I create a definition string and
print it to the screen.

**void Help(std::string argument)**<br/>
This method looks up a command that the user is trying to get
more information on. The command can be for Thursday specific or Linux 
specific. How this method works is by creating an absolute path for 
the file, looping through the file, and looking for the command that 
the user wants to look up. Once found I create a definition string and
print it to the screen.

**void Operator_Command_Parse_Loop(std::vector<std::string> incoming_commands, char * envp[])**<br/>
This method is where I come to process all the incoming operators that are in the vector.
There three rules to follow when looking into this method. Rule #1: You cannot have standard out
before standard in. Rule #2: You can have standard out and standard error after a pipe but not standard in.
Rule #3: You can only have one standard out and standard in each input section. How this method works
is by looping through the entire vector that was passed in. We check for operators, and make sure that
they are not the first argument in the vector. Each operator does something different, and by following the
rules, if standard out is found first or after a pipe is found, standard in is closed until a semicolon is
found. If we find more than one standard error then we just over write it and move forward.

Starting with standard input, I check to make sure that we have not already found standard in, and if we did 
print an error. Else I store the in word in a vector, turn on some flags, and do a check to see if there is 
only one argument after standard in. There can only be one argument after any standard in, standard out, and 
standard error. The only argument that should come after any one of these is a file. So I do a check to make 
sure that there is an operator 2 arguments ahead in the vector. If I over index then we are fine, else there 
is an error. Next I increment the loop iterator to look at the next item, check to make sure that there is not a 
semicolon at the end of the argument. If there was then we set a flag to reset, and get rid of the character 
off the item. Then finally save the file path. 

Next with standard error, I do not care if we keep finding standard error, just because I will just keep over 
writing the file. Now there is something special to the standard out and standard error operators, you can 
add / append to the file if you have used them before hand. So the first thing I do when checking for standard 
error is look for the append operator "2>>" if found I set a flag, else we just keep moving forward. I store the error in the vector and set some flags. I do the same thing that I did in the standard in operato and check 
to see if there is only one argument after it. You can read how I did this in standard in section. 

Next with standard output, the first thing I do is make sure that I have not already found a standard out operator, 
then check to see if I have either one of the following operators ">>" or "1>>". These will append to the file like 
I have mentioned before. Then I set some flags, turn off the ability to go into the standard in section of the code. 
After that I then do the same thing and make sure that there is only one argument after the opeator, look in standard 
input for more information.

Coming in last is the pipe operator. This is the most complex operator out of all four. First thing that I do is 
turn off standard in and reset some other flags. Next, if there are not operators found, and if the pipe flag has 
not already been found then we exec with just the standard output file, which will be a temp filename, becasue we know
that there are going to be commands coming after the operator. Else if we have already found a pipe opeator and now 
that we found another, then we exec with incoming standard input from the previous commands and have another standard 
output temp file. Now if we found operators before the pipe operator then we loop through looking for which ones 
that we found. We only want to run one of the operators because when I send everything to the exec funciton I am passing 
arguments to it if standard out was found as well. The same thing goes for standard out but if I have not found a pipe 
flag before and standard out operator was found first then there is no need for a standard input argument. Else I send 
everything over to the exec function, then afterwards I give the standard input file the standard output file name 
because if the output was saved then the new input needs to have that information.

I clean up after the pipe command and clear out the vectors. Now if I find a semicolon or we have found the last item 
in the vector, then we do almost the exact same steps that we did in the pipe operator here.

**void PromptDisplay()**<br/>
This method builds the prompt to be displayed onto the screen
for the user. Every option has a different prompt setup.

**void Recursive_Directory_Search(std::string path, std::string searchWord, bool showDirectories)**<br/>
This method is a recursive search algorithm to loop through all
of the files in the file system. The commands that use this is find,
and the ls -all. How this method works is by opening the starting 
directory's path, and looping through the contents. If is always 
looking for our search word that the user is trying to find. If the 
system finds a directory then we move into that directory and repeat
the process looking for our search word. Think of this algorithm 
doing what the depth first search algorithm does.

**void Search(std::string argument)**<br/>
This method taking in a word that the user wants a definition on.
How this method works is by taking the string / word that the user wants
more information, taking the first character to determine what file to
open up, and looping through that file to find the word the they want.
But first we have to determine what file to open, and how I did that was
by grabbing the first character and seeing if it is a capital letter, if
so then it is in the correct format. If it was a lower case letter then
I had to make it a capital letter. Then if it wasn't either one of the 
last two possibilities then we return an error. Next I create the file
that we have to use in order to open the file, then test opening it. 
After that I loop through the file looking for the word and if found,
create a definition string and present it to the user.

**void SearchCommands(std::vector<std::string>incomingInput, int signal, char * envp[])**<br/>
---- Gettting updated / Worked on ----

**void SetupAndCloseSystem(int argc, char * envp[])**<br/>
This method gets the system's environment, thursday commands,
and path vectors setup correctly. I would do this in the constructor 
but we need the envp variable. How this method works is buy setting
up the absolute path to load the system commands, get the environment 
variables. We get the path from the environment and then tokenize the 
string by ':' and put it into our vector.