**Program Output**
We have made a long journey of 4276 miles.
Our checking account balance is -20
About 189000 days ago Columbus stood on this spot.

In most programs you will need more than one variable of any given data type. If a program uses two integers, length and width, they could be defined separately, like this:

```
int length;
int width;
```

It is easier, however, to combine both variable definitions on one line:

```
int length, width;
```

You can define several variables of the same type like this, simply separating their names with commas. Program 2-11 illustrates this.

# Program 2-11

```
// This program shows three variables defined on the same line.
#include <iostream>
using namespace std;
int main()
{
   int floors, rooms, suites;
   floors = 15;
   rooms = 300;
   suites = 30;
   cout << "The Grande Hotel has " << floors << " floors\n";
   cout << "with " << rooms << " rooms and " << suites;
   cout << " suites.\n";
   return 0;
}
```

**Program Output**
The Grande Hotel has 15 floors
with 300 rooms and 30 suites.

# Integer and Long Integer Literals

Look at lines 9, 10, and 11 in Program 2-11:

```
floors = 15;
rooms = 300;
suites = 30;
```

Each of these lines contains an integer literal. In C++, integer literals are normally stored in memory just as an int. On a system that uses 2 byte integers and 4 byte longs, the literal 50000 is too large to be stored as an int, so it is stored as a long.