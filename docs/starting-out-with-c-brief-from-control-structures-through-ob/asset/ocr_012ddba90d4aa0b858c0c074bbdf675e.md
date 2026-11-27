# Program 12-2

```
// This program writes data to a file, closes the file,
// then reopens the file and appends more data.
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
   ofstream dataFile;

   cout << "Opening file...\n";
   // Open the file in output mode.
   dataFile.open("demofile.txt", ios::out);
   cout << "Now writing data to the file.\n";
   dataFile << "Jones\n"; // Write line 1
   dataFile << "Smith\n"; // Write line 2
   cout << "Now closing the file.\n";
   dataFile.close(); // Close the file

   cout << "Opening the file again...\n";
   // Open the file in append mode.
   dataFile.open("demofile.txt", ios::out | ios::app);
   cout << "Writing more data to the file.\n";
   dataFile << "Willis\n"; // Write line 3
   dataFile << "Davis\n"; // Write line 4
   cout << "Now closing the file.\n";
   dataFile.close(); // Close the file

   cout << "Done.\n";
   return 0;
}
```

> Output to file demofile.txt
> Jones
> Smith
> Willis
> Davis

The first time the file is opened, the names are written as shown in Figure 12-2.

# Figure 12-2

![](bbox=[0.23, 0.78, 0.78, 0.81])

The file is closed and an end-of-file character is automatically written. When the file is reopened, the new output is appended to the end of the file, as shown in Figure 12-3.

# Figure 12-3

![](bbox=[0.18, 0.9, 0.82, 0.96])