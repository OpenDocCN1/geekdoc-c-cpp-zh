recognize operating system messages because they do not start with the name of the program you are trying to compile.

+   • You receive one or more program language error messages. You can recognize program language error messages because they start with the name of the program followed by a line number and the position where the error was first noticed.

+   • You receive no error messages (only a copyright statement from Microsoft), indicating that the program has compiled successfully.

# What to Do If You Receive an Operating System Error Message

If you receive an operating system message such as “csc is not recognized...,” or “Source file...could not be found,” it may mean that:

+   • You misspelled the command csc.

+   • You misspelled the filename.

+   • You forgot to include the extension .cs with the filename.

+   • You are not within the correct subdirectory or folder on your command line. For example, Figure 1-8 shows the csc command typed in the root directory of the C drive. If the ThreeLinesOutput.cs file is stored in a folder on the C drive rather than in the root directory, then the command shown will not work because the C# file cannot be found.

![](bbox=[0.3, 0.58, 0.89, 0.73])

Figure 1-8 Attempt to compile a program from the root directory at the command line, and error message received

+   • The C# compiler was not installed properly. If you are working on your own computer, you might need to reinstall C#; if you are working in a school laboratory, you need to notify the system administrator.