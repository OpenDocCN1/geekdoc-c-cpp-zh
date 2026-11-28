read. The delimiting character is removed from the stream and discarded. If `getline` is called without the third parameter, the delimiter is assumed to be the end of line character `‘\n’`.

The first parameter, is, must be an object of the class `istream`. It can also be any object of the classes `istringstream`, `ifstream`, or `fstream` (if an `fstream` object is passed, it must have been opened for input). The value returned is a reference to the input stream that was just read. This allows the return value to be tested to ascertain the success or failure of the call as in this code fragment:

```
string str;
if (getline(inputstream, str))
{
    // A line was read and stored in str
    cout << str << endl;
}
else
{
    // An error occurred or we reached end of file
}
```

Alternatively, you can ignore the return value and test the stream in a statement after the call:

```
string str;
getline(inputstream, str);
if (inputstream)
{
    // A line was read and stored in str
    cout << str << endl;
}
else
{
    // An error occurred or we reached end of file
}
```

Program 13-6 is a modification of Program 13-5 that uses the `getline` function to read the file line by line, thereby preserving the whitespace between words.

# Program 13-6

```
// This program uses the getline function to read
// a line of information from the file.
#include <iostream>
#include <string>
#include <fstream>
using namespace std;

int main()
{
    // Variables needed for file input
```