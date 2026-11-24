9. The file **temperatures.dat** contains a list of six temperatures, arranged one per line. Assuming that the file has already been prepared for reading, as described in Exercise 8, write the statements to read in the data from the file and print out the average temperature. You will also need to declare the necessary **float** variables to accomplish this task.

# 10. Fill in the blanks in the following program:

```
#include <iostream>
#include <fstream>
using namespace std;
______ inData;
______ outData;
const float PI = 3.14159265;
float radius;
float circumference;
float area;

int main()
{
    ______ ("inData.dat");
    ______ ("outData.dat");
    ______ >> radius;

    circumference = radius + 2 * PI;
    area = radius + radius + PI;
    cout << "For the first circle, the circumference is "
         << " circumference << " and the area is " << area << endl;
    ______ << radius << " " << circumference << " " << area
         << endl;
    ______ >> radius;

    circumference = radius + 2 * PI;
    area = radius + radius + PI;
    cout << "For the second circle, the circumference is "
         << " circumference << " and the area is " << area << endl;
    ______ << radius << " " << circumference << " " << area
         << endl;

    return 0;
}
```

11. Modify the program in Exercise 10 so that it allows the user to enter the name of the output file instead of having the program use outData.dat.

12. The file stream inFile contains two integer values. Write an input statement that will cause it to enter the fail state.

13. Write a code segment that prompts the user for a file name, reads the file name into a string called filename, and then opens the file stream userFile using the supplied name.

14. Use functional decomposition to write an algorithm for writing and mailing a