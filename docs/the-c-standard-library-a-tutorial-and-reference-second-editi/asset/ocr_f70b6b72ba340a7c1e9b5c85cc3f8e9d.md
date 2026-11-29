If a file stream object is constructed with a string or C-string as an argument, opening the file for reading and/or writing is attempted automatically. Whether this attempt was successful is reflected in the stream's state. Thus, the state should be examined after construction.

The following program first opens the file charset.out, writes the current character set — all characters for the values between 32 and 255 — into this file, and outputs its contents:

```
// io/fstream.cpp
#include <string>        // for strings
#include <iostream>      // for I/O
#include <fstream>       // for file I/O
#include <iomanip>       // for setw()
#include <cstdlib>       // for exit()
using namespace std;

// forward declarations
void writeCharsetToFile (const string& filename);
void outputFile (const string& filename);

int main ()
{
    writeCharsetToFile("charset.out");
    outputFile("charset.out");
}

void writeCharsetToFile (const string& filename)
{
    // open output file
    ofstream file(filename);

    // file opened?
    if (!file) {
        // NO, abort program
        cerr << "can't open output file \"" << filename << "\""
             << endl;
        exit(EXIT_FAILURE);
    }

    // write character set
    for (int i=32; i<256; ++i) {
        file << "value: " << setw(3) << i << " "
             << "char: " << static_cast<char>(i) << endl;
    }

    // closes file automatically
```