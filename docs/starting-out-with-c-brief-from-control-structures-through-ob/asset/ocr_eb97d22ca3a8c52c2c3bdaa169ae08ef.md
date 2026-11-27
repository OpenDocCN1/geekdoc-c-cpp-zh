# Program 12-2 (continued)

```
// Open a file for output.
ofstream outFile("out.txt");

// Get the input file name.
cout << "Enter a file name: ";
cin >> fileName;

// Open the file for input.
inFile.open(fileName);
if (!inFile)
{
    cout << "Cannot open " << fileName << endl;
    return 0;
}

// Process the files.
inFile.get(ch);     // Get a char from file 1
while (!inFile.eof())   // Test for end of file
{
    outFile.put(toupper(ch)); // Write uppercase char to file 2
    inFile.get(ch);   // Get another char from file 1
}

// Close the files.
inFile.close();
outFile.close();

cout << "File conversion done.\n";
return 0;
}
```

# Program Output with Example Input Shown in Bold

Enter a file name: **hownow.txt** [Enter]
File conversion done.

# Contents of hownow.txt

how now brown cow.
How Now?

# Resulting Contents of out.txt

HOW NOW BROWN COW.
HOW NOW
HOW?

# 12.7 Binary Files

CONCEPT: Binary files contain data that is not necessarily stored as ASCII text.

All the files you've been working with so far have been text files. That means the data stored in the files has been formatted as ASCII text. Even a number, when stored in a file with the << operator, is converted to text. For example, consider the following program segment: