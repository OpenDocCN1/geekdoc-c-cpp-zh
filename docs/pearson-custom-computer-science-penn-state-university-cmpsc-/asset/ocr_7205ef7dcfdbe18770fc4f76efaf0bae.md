# Program Screen Output with Example Input Shown In Bold

```
Enter a number: 100 [Enter]
Enter another number: 200 [Enter]
One more time. Enter a number: 300 [Enter]
The numbers were saved to a file.
Done.
```

In Program 17, lines 23 through 25 write the contents of the number1, number2, and number3 variables to the file. Notice that the endl manipulator is sent to the outputFile object immediately after each item. Sending the endl manipulator causes a newline to be written to the file. Figure 17 shows the file's contents displayed in Notepad, using the example input values 100, 200, and 300. As you can see, each item appears on a separate line in the file because of the endl manipulators.

# Figure 17

![](bbox=[0.32, 0.385, 0.65, 0.51])

Program 18 shows an example that reads strings as input from the keyboard and then writes those strings to a file. The program asks the user to enter the first names of three friends, and then it writes those names to a file named Friends.txt. Figure 18 shows an example of the Friends.txt file opened in Notepad.

# Program 18

```
// This program writes user input to a file.
//
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

int main()
{
   ofstream outputFile;
   string name1, name2, name3;

   // Open an output file.
   outputFile.open("Friends.txt");
```