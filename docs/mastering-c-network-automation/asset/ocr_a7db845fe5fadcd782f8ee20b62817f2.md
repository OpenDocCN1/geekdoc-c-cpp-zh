```
}
```

In the above given sample program, we open the file "output.txt" in the "app" mode using the "ios::app" flag. This will open the file for appending, so any new data we write to the file will be added to the end of the file. We then write the string "This is appended to the file." to the file using the output stream operator "<<" and close the file using the "close" function. If the file cannot be opened, we print an error message to the console.

# Truncating a File

To truncate a file, we can open the file in the "trunc" mode. This will delete all the existing data in the file and create a new file.

Example of truncating a file:

```
#include <iostream>
#include <fstream>
using namespace std;
int main()
{
ofstream outFile;
outFile.open("output.txt", ios::trunc);
if (outFile.is_open()) {
outFile << "This is a new file." << endl;
outFile.close();
} else {
cout << "Unable to open file." << endl;
}
return 0;
}
```

In the above given sample program, we open the file "output.txt" in the "trunc" mode using the "ios::trunc" flag. This will delete all the existing data in the file and create a new file. We then write the string "This is a new file." to the file using the output stream operator "<<" and close the file