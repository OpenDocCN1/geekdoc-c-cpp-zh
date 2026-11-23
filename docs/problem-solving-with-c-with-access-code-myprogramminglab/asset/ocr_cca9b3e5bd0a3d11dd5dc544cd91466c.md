# Appending to a File (Optional)

When sending output to a file, your code must first use the member function open to open a file and connect it to a stream of type ofstream. The way we have done that thus far (with a single argument for the file name) always gives an empty file. If a file with the specified name already exists, its old contents are lost. There is an alternative way to open a file so that the output from your program will be appended to the file after any data already in the file.

To append your output to a file named important.txt, you would use a two-argument version of open, as illustrated by the following:

```
ofstream outStream;
outStream.open("important.txt", ios::app);
```

If the file important.txt does not exist, this will create an empty file with that name to receive your program's output, but if the file already exists, then all the output from your program will be appended to the end of the file so that old data in the file is not lost. This is illustrated in Display 6.3.

# DISPLAY 6.3 Appending to a File (Optional) (part 1 of 2)

```
//Appends data to the end of the file data.txt.
#include <fstream>
#include <iostream>

int main()
{
    using namespace std;

    cout << "Opening data.txt for appending.\n";
    ofstream fout;
    fout.open("data.txt", ios::app);
    if (fout.fail( ))
    {
        cout << "Input file opening failed.\n";
        exit(1);
    }

    fout << "5 6 pick up sticks.\n"
         << "7 8 ain't C++ great!\n";

    fout.close( );
    cout << "End of appending to file.\n";

    return 0;
}
```