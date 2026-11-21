The new operator produces a new, nameless variable and returns a pointer that points to this new variable. You specify the type for this new variable by writing the type name after the new operator. Variables that are created using the new operator are called dynamic variables because they are created and destroyed while the program is running. The program in Display 9.2 demonstrates some simple operations on pointers and dynamic variables. Display 9.3 illustrates the working of the program in Display 9.2. In Display 9.3, variables are represented as boxes and the value of the variable is written inside the box. We have not shown the actual numeric addresses in the pointer variables. The actual numbers are not important. What is important is that the number is the address of some particular variable. So, rather than use the actual number of the address, we have merely indicated the address with an arrow that points to the variable with that address. For example, in illustration (b) in Display 9.3, p1 contains the address of a variable that has a question mark written in it.

# DISPLAY 9.2 Basic Pointer Manipulations (part 1 of 2)

```
//Program to demonstrate pointers and dynamic variables.
#include <iostream>
using namespace std;

int main( )
{
    int *p1, *p2;

    p1 = new int;
    *p1 = 42;
    p2 = p1;

    cout<< "*p1 = " << *p1 << endl;
    cout<< "*p2 = " << *p2 << endl;

    *p2 = 53;
    cout<< "*p1 = " << *p1 << endl;
    cout<< "*p2 = " << *p2 << endl;

    p1 = new int;
    *p1 = 88;

    cout<< "*p1 = " << *p1 << endl;
    cout<< "*p2 = " << *p2 << endl;
    cout<< "Hope you got the point of this example!\n";
    return 0;
}
```