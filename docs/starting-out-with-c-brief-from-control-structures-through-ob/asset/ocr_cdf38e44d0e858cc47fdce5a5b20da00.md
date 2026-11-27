store the string in the array anyway, overwriting whatever is in memory next to the array. This type of error is known as a buffer overrun, and can lead to serious problems if not prevented. An input field width solves this problem by telling cin how many characters to read.

Here is a statement defining an array of 10 characters and a cin statement reading no more characters than the array will hold:

```
char word[10];
cin >> setw(10) >> word;
```

The field width specified is 10. cin will read one character less than this, leaving room for the null character at the end. Program 3-22 illustrates the use of the setw manipulator with cin.

# Program 3-22

```
// This program uses setw with the cin object.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   const int SIZE = 5;
   char word[SIZE];

   cout << "Enter a word: ";
   cin >> setw(SIZE) >> word;
   cout << "You entered " << word << endl;
   return 0;
}
```

# Program Output with Example Input Shown in Bold

Enter a word: Eureka [Enter]
You entered Eure

In this program, cin only reads 4 characters into the word array. Without the field width, cin would have written the entire word “Eureka” into the array, overflowing it. Figure 3-5 illustrates the way memory would have been affected by this. The shaded area is the 5 bytes of memory used by the array. The word “Eureka” with its null terminator would spill over into the adjacent memory. Anything that was stored there would be destroyed.

# Figure 3-5

![](bbox=[0.25, 0.8, 0.75, 0.93])