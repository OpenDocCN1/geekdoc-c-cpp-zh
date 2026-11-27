Think of this file as consisting of three records. A record is a complete set of information about a single item. Also, the fields in a record are related. The first field in the file is the person's name. The second field is the person's street address. The third field is the person's street address or post office box, city, state, and ZIP code. Notice that each field ends with a $ character, and each record ends with a $ character. Example 13-21 demonstrates how a getline function can be used to detect the $ characters.

# Program 13-11

```
/* This file demonstrates the getline function with a
// non-specific delimiter.
#include <cstdio>
#include <cstdlib>
#include <cstring>
using namespace std;

int main()
{
    // Variables needed to read file.
    const int LENGTH = 81;
    char input[LENGTH];

    // Open the file.
    fstream dataFile("addresses.txt", ios::in);

    if (!dataFile)
    {
        cout << "Error opening file.\n";
        return 0;
    }
}
```