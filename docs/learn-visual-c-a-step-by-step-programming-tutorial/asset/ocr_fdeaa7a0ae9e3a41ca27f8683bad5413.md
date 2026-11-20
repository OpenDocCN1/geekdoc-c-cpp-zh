# Sequential File Output (Variables)

We will first look at writing values of variables to sequential files. The initial step in accessing any sequential file (either for input or output) is to open the file, knowing the name of the file. Visual C# uses the StreamWriter class to open a file for output. This class uses the Visual C# IO (input/output) namespace, so for any application using file input and output, you will need to add this line to the code: using System.IO;

You will see similar using statements at the very top of the code window. These statements load in needed system utilities. Type it there. If you omit the line and try to use any file input/output functions you will receive an error message something like: The type or namespace name 'StreamWriter' could not be found (are you missing a using directive or an assembly reference?) The constructor for opening a sequential file (myFile) for output is: StreamWriter outputFile = new StreamWriter(myFile);

where myFile is the name (a string) of the file to open and outputFile is the returned StreamWriter object used to write variables to disk. The filename must be a complete path to the file. As you type this line, the Intellisense feature of the IDE will help you fill in the arguments.

A word of warning - when you open a file using the StreamWriter class, if the file already exists, it will be erased immediately! So, make sure you really want to overwrite the file. Using the SaveFileDialog control (discussed in this chapter) can prevent accidental overwriting. Just be careful. You can open and add to an existing sequential file by opening it using this overloaded version of the constructor: StreamWriter outputFile = new StreamWriter(myFile, true);

The second argument (true) is a bool type specifying you want to add information. If the file doesn't exist or can't be found, it will be created as an empty file.

When done writing to a sequential file, it must be closed using the Close method. For our example, the syntax is: outputFile.Close();

Once a file is closed, it is saved on the disk under the path (if used) and filename used to open the file.

Information (variables or text) is written to a sequential file in an appended fashion. Separate Visual C# statements are required for each appending. There are two different ways to write variables to a sequential file. You choose which method you want based on your particular application.

The first method uses the Write method. For a file opened as outputFile, the syntax is to print a variable named myVariable is: outputFile.Write(myVariable);

This statement will append the specified variable to the current line in the sequential file. If you only use Write for output, everything will be written in one very long line. And, if no other characters (delimiters) are entered to separate variables, they will all be concatenated together.

Example using Write method: int a; string b;