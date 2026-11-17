```
#include <iostream>
#include <fstream>
using namespace std;
int main()
{
    ofstream write("C:\\Users\\Creator\\OUR_FILE.txt");
    write << "...";
    return 0;
}
```

Within the parenthesis in front of the file creator statement on Line 8, include your desired path. In the program above, C:\\Users\\Creator\\OUR_FILE is the chosen path where the stored keystrokes would follow to OUR_FILE (the file name) where they will be stored. Having done this, your file name is formed and a path to it is specified.