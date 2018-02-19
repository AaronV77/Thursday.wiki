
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

**int Check_Input_Loop(std::string incoming_input, char * envp[])**<br/>
---- In progress ----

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

**int Operator_Command_Parse_Loop(std::vector<std::string> incoming_commands, char * envp[])**<br/>
---- In Progress ----

**void PromptDisplay()**<br/>
This method builds the prompt to be displayed onto the screen
for the user. Every option has a different prompt setup. This method
was last updated on 2/18/2018.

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