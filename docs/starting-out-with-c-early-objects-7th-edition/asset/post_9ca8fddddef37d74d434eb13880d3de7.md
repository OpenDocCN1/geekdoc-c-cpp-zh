
## Using Variable File Names

You have already learned how to specify names of files to be opened or created by coding the name as a string literal into your program. For example, to read from a file called demoFile.txt, you would write

```
while not eof(f) do
```

While this is convenient for student programs, real-world applications must require the user to specify the name of the file the user wants to use. To do this, define an array of characters to hold the name of the file, read the name into the array, and then pass the array to the open function:

```
char filename[80];
cin >> filename; // read the name of the file
infile.open(filename);
```

You should be aware that the open function of the fstream class expects a C-string object and will not accept C++ string objects. If you already have the name of the file in a string object, you need to extract the C-string data from the string object:

```
string filename;
cout << "Enter the name of the file: ";
getline(cin, filename);
infile.open(filename.c_str());
```

Using a string object as the filename has the disadvantage of requiring an extra step to extract the C-string, but it has the advantage of avoiding possible buffer overflow problems if the name of the file typed by the user is longer than the array can hold.

## How the Program Locates Files

The name of a file being given to a program can be simple, consisting of just the name of the file, as in

```
spells.dat
```

or it can be a full pathname like C:\log\program\giggle.txt which specifies the path through the directory structure to the file that the computer should follow to locate the file. Generally, the full pathname has to be specified unless the file is located in the current directory. When the program is executed, the current directory is where the user is in when he or she executes the program from the command line. This will usually be the directory containing the .EXE file with the program's executable code.

NOTE: The notion of a current directory does not apply if you are executing your program from within your compiler's development environment. In this case, pathnames will be searched for in a default directory. The default directory is usually the one in which your project source files are kept. For further information, see the appendices for Borland C++ Builder, and Microsoft Visual C++.

## Using the fstream Object

File stream objects require the programmer to specify whether the object will be used for input, output, or both. This is done through the use of file mode flags. The file mode flag is an option, or flag, that the programmer can set to determine how the file will be used. The file mode flags are members of the file stream objects and are used as an optional second parameter.

File open modes are predefined values that are members of the ios class. The ios::in flag is for input, ios::out for output, ios::ate sets the initial position at the end of the file. For example, we can open a file input.dat for input, and output.dat for output. We can open fstream object and the appropriate file modes as follows:

```
#include <fstream>
fstream openFile("data.dat", ios::in | ios::out);
```

It is possible to combine several flags when opening a file. This is achieved through the bitwise OR operator `|`. The bitwise OR operator, which operates on the same key as the broken pipe key on keyboards, is discussed further in Appendix N.

Next is an example of combining file mode flags to open a file for both reading and writing:

```
fstream dataFile("data.dat", ios::in | ios::out);
```

## Reading and Writing Files

File stream objects have a lot of the same member functions as, and behave similarly to, `cin` and `cout`. For example, the insertion operator `<<`, the extraction operator `>>`, many member functions such as `getline` and `get`, and the `eof` member function all work with file stream objects just the same way they work with stream objects as they do with the `iostream` objects. In fact, even the same header file, `<iostream>`, works with file stream objects.

Program 13-1 shows the use of the insertion operator and of the `getline` function for writing, writes two sentences to it, closes the file, and then opens the file for reading. The contents of the file are then printed on the screen.

### Program 13-1

```
1 //This program demonstrates the use of an fstream object
2 //to set file mode flags.
3 #include <iostream>
4 #include <fstream>
5 using namespace std;
6
7 int main()
8 {
9    fstream dataFile; // File object
10   string buffer; // Used to read line from file
11
12   // Create a new file named myfile.dat to write to.
13   dataFile.open("myfile.dat", ios::out);
14
15   // Write two lines to the file.
16   dataFile << "Now is the time for all good men" << endl;
17   dataFile << "to come to the aid of their country." << endl;
18
19   // Close the file.
20   dataFile.close();
21
22   // Open the file for input.
23   dataFile.open("myfile.dat", ios::in);
24
25   // Read a line into a buffer and print the line.
26   getline(dataFile, buffer);
27   cout << buffer << endl;
28
29   // Read a second line and print it.
30   getline(dataFile, buffer);
31   cout << buffer << endl;
32
33   // Close the file.
34   dataFile.close();
35 }
```

### Program Output

Now is the time for all good men
to come to the aid of their country.

There are other file modes besides ios::in and ios::out. Although we have illustrated file modes for fstream objects, file modes can be used with any of the file stream classes. Of course, some file modes do not make sense with certain file stream objects. For example, you should not open an ifstream object with an ios::out mode. Certain file streams are opened with some of the modes already set by default. Table 13-2 gives details on default modes for ifstream and ofstream object.

| File Type | Default Open Mode |
| :--- | :--- |
| `ios::nocreate` | The file is opened for output only. Information may be written to the file, but not read from the file. If the file does not exist, it is created. If the file already exists, its contents are deleted before the file is opened. |
| `ios::noreplace` | The file is opened for output only. Information may be read from the file, but not written to the file. If the file does not exist, it is created. If the file already exists, the open operation fails. |

Many times when a program opens a file for output, the assumption is that no file for that name already exists. The intention is to create a new file to hold data generated by the program. If a file with the same name already exists, opening a file for output is to delete any existing file of the same name and replace it with a new, empty file. This is not fine if the data already in the file is to be preserved and new data being generated is to be appended to the end of the file. The `ios::nocreate` flag specifies that an attempt to open a file for output should fail if the file already exists. This protects important files from deletion or modification.

> NOTE: When used by itself, the `ios::nocreate` flag causes the `open()` to fail if the file already exists. When it is used with the `ios::app` flag, however, the file's existing contents are preserved. If the file does not exist, it is created.

The `ios::ate` flag, which can be used with the `ios::app` mode, opens a file, writes two names to the file, and then closes the file. The program then reopens the file in append mode, adds two more names, closes the file, and terminates.

```
1 # This program writes information to a file, closes the file,
2 # then reopens it and appends more information.
3
4 #!/usr/bin/env python3
5 # -*- coding: utf-8 -*-
6
7 import main
8 def main():
9     # open a file to write to, and write to it.
10    outfile = open("demofile.txt", "w")
11    outfile.write("John Smith")
12    outfile.write("Jill")
13    outfile.close()
14
15    # Close the file.
16    outfile.close()
17
18    # Open the same file in append mode, and write to it.
19    outfile = open("demofile.txt", "a")
20    outfile.write("Jill")
21    outfile.write("Jill")
22    outfile.close()
23
24    # Close the file.
25    outfile.close()
26
27    return 0
```

```
Output to file guests.txt
James
Smith
Bob
Davis
```

Table 13-3 gives a list of file mode flags and their meanings.

## Table 13-3 File Mode Flags
