# Program 3-30 (continued)

```
18 inFile >> name; // Read name 2 from the file
19 cout << name << endl; // Display name 2
20
21 inFile >> name; // Read name 3 from the file
22 cout << name << endl; // Display name 3
23
24 inFile >> name; // Read name 4 from the file
25 cout << name << endl; // Display name 4
26
27 inFile.close(); // Close the file
28 cout << "\nDone.\n";
29 return 0;
30 }
```

# Program Screen Output

Reading data from the file.
Bach
Beethoven
Mozart
Schubert
Done.

Data is read from files in a sequential manner. When a file is first opened, the file stream object’s read position is at the first byte of the file. The first read operation extracts data starting at the first byte. As data is read, the file stream object’s read position advances through the file.

When the >> operator extracts data from a file, it expects to read pieces of data that are separated by whitespace characters (spaces, tabs, or newlines). In Program 3-30, the following statement reads a string from the file:

```
inFile >> name;
```

In the statement above, the >> operator extracts a string because name is a character array. Figure 3-13 shows the first 5 bytes in the file:

# Figure 3-13

| B | a | c | h | \\n | -- |

The >> operator will extract all of the characters up to the newline, so “Bach” is the first string read from the file. After “Bach” is extracted, the file stream object will be positioned so the following read operation would extract the string “Beethoven.” This procedure is followed until all four strings have been read from the file.

Sometimes, when a program has a substantial amount of input, it is preferable to read the input from a file instead of the keyboard. For example, consider Program 3-31. It reads the length and width of five rectangles from a file and displays the area of each rectangle on the screen.