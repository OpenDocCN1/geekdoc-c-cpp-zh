```
ifstream infile;
infile.open("customers.txt");
if (!infile)
{
cout << "Error opening file.\n";
}
```

Another way to detect a failed attempt to open a file is with the fail member function, as shown in the following code.

```
ifstream infile;
infile.open("customers.txt");
if (infile.fail())
{
cout << "The customers.txt file could not be opened.\n";
exit(EXIT_FAILURE); // Have the program exit in the default directory.
cout << "Where your program expects to find it.\n";
}
```

The fail member function returns true whenever an attempted file input or output operation fails. When using file I/O, you should always test the file stream object to make sure the file was opened successfully. If the file could not be opened, the user should be informed and appropriate action taken by the program.

# 14.5 Focus on Testing and Debugging: Validating Output Results

CONCEPT: When testing a newly created or modified program, the output it produces must be carefully examined to ensure it is correct.

Once a program being developed has been designed, written in a programming language, and found to compile and link without errors, it is easy to jump to the conclusion that it works correctly. This is especially true if it runs without producing any runtime errors. However, just because a program runs and produces output does not mean that it is correct.