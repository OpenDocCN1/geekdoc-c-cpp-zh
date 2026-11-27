```
// Read characters from cin and get to file.
cin.get(ch);
while (ch != '~')
{
    dataFile.put(ch);
    cin.get(ch);
}
dataFile.put(ch);
// Close the file.
dataFile.close();
return 0;
}
```

**Program Screen Output with Example Input Shown in Bold**
Type a sentence and be sure to end it with a period.
I am on my way to becoming a great programmer.(Enter)
Rewinding Contents of the File: rewind.cxx
I am on my way to becoming a great programmer.

# Rewinding a File

Many times it is useful to open a file, process all the data in it, rewind the file back to the beginning of the file, and process it again in a slightly different fashion. For example, a user may ask the program to search a database for all records of some other kind.

![](bbox=[0.1, 0.65, 0.15, 0.75])

# Rewinding a File

Rewinding a file offers a number of different member functions that can be used to move around in a file. One such method is the `seekg(offset, place);`

member function of the input stream classes (the file "seek" to a certain place in the file; the "g" is for "get" and denotes that