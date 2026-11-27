```
// This program demonstrates how a local variable or constant
// can shadow the name of a global variable or constant.
#include <iostream>
using namespace std;

void california(); // Function prototype

const int BIRDS = 500; // Global constant

int main()
{
    int birds;
    cout << "In main there are " << BIRDS << " birds.\n";
    california();
    return 0;
}

//*********************************************************
// Definition of function california. *
//*********************************************************
void california()
{
    const int BIRDS = 10000; // Local constant
    cout << "In california there are " << BIRDS << " birds.\n";
}
```

**Program Output**
In main there are 500 birds.
In california there are 10000 birds.

When the program is executing in the main function, the global constant birds, which is set to 500, is visible. The cout statement in line 12 displays "In main there are 500 birds." (My apologies to folks living in Maine for the difference in spelling.) When the program is executing in the california function, however, the local constant birds shadows the global constant birds. When the california function accesses the BIRDS, it accesses the local constant. That is why the cout statement in line 24 displays "In california there are 10000 birds."

# 6.11 Static Local Variables

If a function is called more than once in a program, the values stored in the function's local