second function, showRec, accepts an Info structure as its argument and displays its contents on the screen.

# The tellp and tellg Member Functions

File stream objects have two more member functions that may be used for random file access: tellp and tellg. Their purpose is to return, as a long integer, the current byte number of a file's read and write position. As you can guess, tellp is used to return the write position and tellg is used to return the read position. Assuming pos is a long integer, here is an example of the functions' usage:

```
pos = outFile.tellp();
pos = inFile.tellg();
```

Program 13-16 demonstrates the tellg function. It opens the letters.txt file, which was also used in Program 13-14. The file contains the following characters:

abcdefghijklmnopqrstuvwxyz

# Program 13-16

```
1 // This program demonstrates the tellg function.
2
3 #include <iostream>
4 #include <fstream>
5 #include <cctype> // For toupper
6 using namespace std;
7
8 int main()
9 {
10 // Variables used to read the file
11 long offset;
12 char ch,
13 char response; //User response
14
15 // Create the file object and open the file
16 fstream file("letters.txt", ios::in);
17 if (!file)
18 {
19 cout << "Error opening file.";
20 return 0;
21 }
22 // Work with the file
23 do
24 {
25 // Where in the file am I?
26 cout << "Currently at position "
27 << file.tellg() << endl;
28
29 // Get a file offset from the user.
30 cout << "Enter an offset from the "
31 << "beginning of the file: ";
32 cin >> offset;
```