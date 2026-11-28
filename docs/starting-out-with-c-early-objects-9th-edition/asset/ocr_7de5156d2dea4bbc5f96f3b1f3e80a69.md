# Program 5-21 (continued)

```
24   else // The file could not be found and opened
25   {
26     // Display an error message
27     cout << "Error opening the file.\n";
28   }
29   return 0;
30 }
```

# Program Output (when ListOfNumbers.txt does not exist)

Error opening the file.

Let’s take a closer look at certain parts of the code. Line 12 calls the open member function to open the file ListOfNumbers.txt and associate it with the ifstream object named inputFile. Then the if statement in line 15 tests the value of inputFile as if it were a Boolean expression. When tested this way, inputFile will give a true value if the file was successfully opened. Otherwise it will give a false value. As the example output shows, the program displays an error message if it could not open the file.

Another way to detect a failed attempt to open a file is with an ifstream class member function named fail, as shown in the following code:

```
ifstream inputFile;
inputFile.open("customers.txt");

if (inputFile.fail())
   cout << "Error opening file.\n";
else
{
   // Process the file
}
```

The fail member function returns true when an attempted file operation fails (i.e., is unsuccessful) and returns false otherwise. When using file I/O, it is a good idea to always test the file stream object to make sure the file was opened successfully before attempting to use it. If the file could not be opened, the user should be informed and the program should handle the situation in an appropriate manner.

# Checkpoint

+   5.24 A) What is an output file? B) What is an input file?
+   5.25 What header file must be included in a program to use files?
+   5.26 What five steps must be taken when a file is used by a program?
+   5.27 What is the difference between a text file and a binary file?
+   5.28 What is the difference between sequential access and random access?
+   5.29 What type of file stream object do you create if you want to write data to a file?
+   5.30 What type of file stream object do you create if you want to read data from a file?