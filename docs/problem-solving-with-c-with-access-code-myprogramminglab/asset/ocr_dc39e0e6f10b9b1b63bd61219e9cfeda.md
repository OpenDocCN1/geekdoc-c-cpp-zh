read the input. If we instead use the extraction operator >> to read the input, the program would skip over all the whitespace, which means that none of the blanks and none of the new-line characters '\n' would be read from the input file, so they would not be copied to the output file. Also notice that the member function eof is used to detect the end of the input file and end the while loop.

# Predefined Character Functions

In text processing, you often want to convert lowercase letters to uppercase or vice versa. The predefined function toupper can be used to convert a lowercase letter to an uppercase letter. For example, toupper('a') returns 'A'. If the argument to the function toupper is anything other than a lowercase letter, then toupper simply returns the argument unchanged. So toupper('A') also returns 'A'. The function tolower is similar except that it converts an uppercase letter to its lowercase version.

The functions toupper and tolower are in the library with the header file cctype, so any program that uses these functions, or any other functions in this library, must contain the following #include directive:

```
#include <cctype>
```

# DISPLAY 6.8 Editing a File of Text (part 1 of 2)

```
1 //Program to create a file called cplusal.dat that is identical to the file
2 //cad.dat, except that all occurrences of 'C' are replaced by "C++".
3 //Assumes that the uppercase letter 'C' does not occur in cad.dat except
4 //as the name of the C programming language.
5
6 #include <fstream>
7 #include <iostream>
8 #include <cstdlib>
9 using namespace std;
10 void add_plus_plus(ifstream& in_stream, ofstream& out_stream);
11 //Precondition: in_stream has been connected to an input file with open.
12 //Postcondition: The contents of the file connected to in_stream have been
13 //copied into the file contents to out_stream, but with each 'C' replaced
14 //by "C++". (The files are not closed by this function.)
15
16 int main( )
17 {
18     ifstream fin;
19     ofstream fout;
20     cout << "Begin editing files.\n";
21     fin.open("cad.dat");
22     if (fin.fail( ))
   {
```