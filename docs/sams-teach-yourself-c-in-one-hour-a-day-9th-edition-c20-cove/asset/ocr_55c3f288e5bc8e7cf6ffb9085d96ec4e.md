# Output

File open successful
Finished writing to file, will close now

Content of file HelloFile.txt:

My first text file!
Hello file!

# Analysis

Line 7 opens the file in mode ios_base::out—that is, exclusively for writing. In Line 9 you test if open() succeeded and then proceed to write to the file stream using the insertion operator << as shown in Lines 13 and 14. Finally, you close at Line 17 and return.

# Note

Listing 27.8 demonstrates how you are able to write into a file stream the same way as you would write to the standard output (console) using cout.

This indicates how streams in C++ allow for a similar way of handling different devices, writing text to the display via cout in the same way one would write to a file via ofstream.

# Reading a Text File by Using open() and the Operator >>

You can read a file by using fstream and open it by using the flag ios_base::in or by using ifstream. Listing 27.9 shows how to read text from the file HelloFile.txt, created in Listing 27.8.

# Input

# Listing 27.9 Reading Text from the File HelloFile.txt (Created in Listing 27.8)

```
0: #include<fstream>
1: #include<iostream>
2: #include<string>
3: using namespace std;
4:
5: int main()
6: {
7:     ifstream myFile;
8:     myFile.open("HelloFile.txt", ios_base::in);
9:
10:    if(myFile.is_open())
```