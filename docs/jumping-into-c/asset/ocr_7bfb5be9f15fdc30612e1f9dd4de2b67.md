```
my_array[ 10 ] = 4; // tries to write an eleventh element
```

The array is only ten elements large, so the last valid array index is nine. Using an index of 10 isn't valid and may in fact cause your program to crash! (I'll explain why once we talk about how memory works.) The most common scenario where this will happen is if you are writing a loop over an array:

# BAD CODE

```
int vals[ 10 ];
for ( int i = 0; i <= 10; i++ )
{
    cin >> vals[ i ];
}
```

Here, the array has ten elements, but the loop condition is checking whether i is less than or equal to 10; this meaning it will write data into vals[ 10 ], which it ought not do. Unfortunately, despite its normal fastidiousness, the compiler will not tell you about these bugs. You will only know you have a problem when your program crashes or behaves very strangely because the changed value is used by some other code.

# Sorting arrays

Let's take a stab at answering the question I raised earlier: “How would you take 100 values and sort them?” The basic skeleton of the code should now be fairly clear; you need a loop that reads in 100 integers from the user:

```
#include <iostream>
using namespace std;
int main ()
{
    int values[ 100 ];
    for ( int i = 0; i < 100; i++ )
    {
        cout << "Enter value " << i << ": ";
        cin >> values[ i ];
    }
}
Sample Code 31: read_ints.cpp
```

That's the easy part—now that you've got the data read in, how do you sort it? The way most people naturally sort things is that they find the lowest value in a list, and move it to the beginning. Then they find the second lowest value in the list, and move it right after the first. Then you find the third lowest value in the list, and move it after the second.

Visually, if you were sorting the list

+   3, 1, 2

You'd first move 1 to the beginning of the list