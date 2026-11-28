# Program 13-8 (continued)

```
26 // Read file one character at a time and echo to screen
27 ch = file.get();
28 while (ch != EOF)
29 {
30 cout << ch;
31 ch = file.get();
32 }
33
34 // Close file
35 file.close();
36 return 0;
37 }
```

Program 13-8 will display the contents of any file. Because the get function does not skip whitespaces, all the characters will be shown exactly as they appear in the file.

The second version of get takes a reference to a character variable to read into and returns the stream that was read from. If you use this version of the function, you must test the stream to determine whether the operation was successful. The behavior of Program 13-8 will not change if you replace lines 27–32 with following code:

```
27 file.get(ch);
28 while (!file.fail())
29 {
30 cout << ch;
31 file.get(ch);
32 }
```

# The peek Member Function

The peek member function is similar to get, but there is an important difference. When the get function is called, it returns the next character available from the input stream and removes that character from the stream. In contrast, the peek function returns a copy of the next character available without removing it from the stream. Thus get() reads a character from the file, but peek() just “looks” at the next character without actually reading it. To see the difference, suppose that a newly opened file contains the string "abc". Then the sequence of statements

```
char ch = inFile.get(); // Read a character
cout << ch; // Output the character
ch = inFile.get(); // Read another character
cout << ch; // Output the character
```

will print the two characters "ab" on the screen. However, the statements

```
char ch = inFile.peek(); // Return the next character without reading it
cout << ch; // Output the character
ch = inFile.get(); // Now read the next character
cout << ch; // Output the character
```

will print the two characters "aa" on the screen.