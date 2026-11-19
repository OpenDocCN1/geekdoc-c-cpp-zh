```
// Enter a source file
cout << "Enter a source file name: ";
string inputFilename;
cin >> inputFilename;
// Enter a target file
cout << "Enter a target file name: ";
string outputFilename;
cin >> outputFilename;
// Create input and output streams
ifstream input(inputFilename.c_str());
ofstream output(outputFilename.c_str());
if (input.fail())
{
    cout << "inputFilename << " does not exist" << endl;
    cout << "Exit program" << endl;
    return 0;
}
char ch = input.get();
while (!input.eof()) // Continue if not end of file
{
    output.put(ch);
    ch = input.get(); // Read next character
}
input.close();
output.close();
cout << "\nCopy Done" << endl;
return 0;
}
```

![](bbox=[0.105, 0.605, 0.805, 0.675])

The program prompts the user to enter a source file name in line 11 and a target file name in line 16. An input object for inputFilename is created in line 19 and an output object for outputFilename in line 20. File names must be C-strings. inputFilename.c_str() returns a C-string from string inputFilename.

Lines 22-27 check whether the input file exists. Lines 30-34 read characters repeatedly one at a time using the get function and write the character to the output file using the put function.

Suppose lines 29-34 are replaced by the following code:

```
while (!input.eof()) // Continue if not end of file
{
    output.put(input.get());
}
```

What will happen? If you run the program with this new code, you will see that the new file is one byte larger than the original one. The new file contains an extra garbage character at the end. This is because when the last character is read from the input file using input.get().