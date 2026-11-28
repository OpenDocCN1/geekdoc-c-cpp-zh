storage space. If the programmer uses `cin` to read a value into a C-string and the user types in more characters than it can hold, `cin` will store all the characters anyway. The ones that don't fit will spill over into the following memory cells, overwriting whatever was previously stored there. This type of error, known as a *buffer overrun*, can lead to serious problems.

One way to prevent this from happening is to use the `setw` stream manipulator. This manipulator, which we used earlier in this chapter to format output, can also be used to control the number of characters that `cin >>` inputs on its next read, as illustrated here:

```
char word[5];
cin >> setw(5) >> word;
```

Another way to do the same thing is by using the `cin` width function.

```
char word[5];
cin.width(5);
cin >> word;
```

In both cases the field width specified is 5 and `cin` will read, at most, one character less than this, leaving room for the null character at the end. Program 3-28 illustrates the use of the `setw` manipulator with `cin`, while Program 3-29 uses its width function. Both programs produce the same output.

# Program 3-28

```
// This program uses setw with the cin object.
#include <iostream>
#include <iomanip> // Header file needed to use stream manipulators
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

# Program 3-29

```
// This program uses cin's width function.
#include <iostream>
#include <iomanip> // Header file needed to use stream manipulators
using namespace std;

int main()
{
   const int SIZE = 5;
   char word[SIZE];
```