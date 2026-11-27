+   • Some operating systems limit the number of files that may be open at one time. When a program closes files that are no longer being used, it will not deplete more of the operating system's resources than necessary.

Calling the file stream object's close member function closes a file. Here is an example:

```
outputFile.close();
```

# Writing Data to a File

You already know how to use the stream insertion operator (<<) with the cout object to write data to the screen. It can also be used with file stream objects to write data to a file.

Assuming outputFile is a file stream object, the following statement demonstrates using the << operator to write a string to a file:

```
outputFile << "I love C++ programming";
```

This statement writes the string "I love C++ programming" to the file associated with outputFile. As you can see, the statement looks like a cout statement, except the file stream object name replaces cout.

![](bbox=[0.08, 0.34, 0.15, 0.43])

Here is a statement that writes both a string and the contents of a variable to a file:

```
outputFile << "Price: " << price;
```

The statement above writes the stream of data to outputFile exactly as cout would write it to the screen.

Program 3-29 demonstrates opening a file, writing data to the file, and closing the file.

# Program 3-29

```
// This program writes data to a file.
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
    ofstream outputFile;
    outputFile.open("demofile.txt");
    cout << "Now writing data to the file.\n";
    // Write 4 great names to the file
    outputFile << "Bach\n";
    outputFile << "Beethoven\n";
    outputFile << "Mozart\n";
    outputFile << "Schubert\n";
    // Close the file
    outputFile.close();
    cout << "Done.\n";
    return 0;
}
```