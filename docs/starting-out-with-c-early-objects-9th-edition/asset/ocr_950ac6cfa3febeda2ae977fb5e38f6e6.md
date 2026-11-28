# Program 3-27

```
// This program uses cin's width function.
#include <iostream>
#include <iomanip> // Header file needed to use stream manipulators
using namespace std;

int main()
{
   const int SIZE = 5;
   char word[SIZE];

   cout << "Enter a word: ";
   cin.width(SIZE);
   cin >> word;
   cout << "You entered " << word << endl;
   return 0;
}
```

# Program Output for Programs 3-26 and 3-27 with Example Input Shown in Bold

Enter a word: Eureka[Enter]
You entered Eure

In Program 3-27, cin only reads and stores four characters into word. If the field width had not been specified, cin would have written the entire word “Eureka” into memory, overflowing the space set up to hold word. Figure 3-8 illustrates the way memory would have been affected by this. The shaded area is the 5 bytes of memory allocated to hold the C-string.

# Figure 3-8

![](bbox=[0.253, 0.602, 0.742, 0.782])

There are three important points to remember about the way cin handles field widths:

+   - The field width only pertains to the very next item entered by the user.
+   - To leave space for the ‘\0’ character, the maximum number of characters read and stored will be one less than the size specified.
+   - If cin comes to a whitespace character before reading the specified number of characters, it will stop reading.