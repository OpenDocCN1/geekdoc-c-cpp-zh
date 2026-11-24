> **SOFTWARE MAINTENANCE CASE STUDY: Adding File Input/Output to a Program**
> 
> will appear to go dead (to hang). Here's the reason: Execution reaches the input statement and the computer waits for you to enter the data from the keyboard. Of course, you don't know that the computer is waiting, because no message on the screen prompts you for input, and you are assuming (wrongly) that the program is getting its input from a data file. So the computer waits, and you wait, and the computer waits, and you wait. Every programmer at one time or another has had the experience of into a variable, and pass the variable as an argument to the open function. In principle, the following code should accomplish what we want. Unfortunately, the compiler does not allow it.

```
ifstream inFile;
string fileName;
cout << "Enter the input file name: ";
cin >> fileName;
inFile.open(fileName); // Compile-time error
```

The problem is that the open function does not expect an argument of type string. Instead, it expects a C string. A C string (so named because it originated in the C language, the forerunner of C++) is a limited form of string whose properties we discuss much later in this book. A literal string, such as "datafile.dat", happens to be a C string and thus is acceptable as an argument to the open function.

To make this code work correctly, we need to convert a string variable to a C string. The string data type provides a value-returning function named c_str that is applied to a string variable as follows:

```
fileName.c_str()
```

This function returns the C string that is equivalent to the one contained in the fileName variable. (The original string contained in fileName is not changed by the function call.) The primary purpose of the c_str function is to allow programmers to call library functions that expect C strings, not string strings, as arguments.

The following program reads in a file and prints the first line on the file. The file and output are shown following the program.