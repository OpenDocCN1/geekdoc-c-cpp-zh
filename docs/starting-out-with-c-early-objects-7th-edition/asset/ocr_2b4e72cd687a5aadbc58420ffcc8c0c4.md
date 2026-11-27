```
```cpp
// This program shows that variables defined in a function
// are hidden from other functions.
#include <iostream>
using namespace std;

void anotherFunction(); // Function prototype

int main()
{
    int num = 1; // Local variable

    cout << "In main, num is " << num << endl;
    anotherFunction();
    cout << "Back in main, num is " << num << endl;
    return 0;
}

//**************************************************************
// Definition of function anotherFunction. *
// This function displays the value of its local variable num. *
//**************************************************************

void anotherFunction()
{
    int num = 20; // Local variable

    cout << "In anotherFunction, num is " << num << endl;
}
```
```

In mainFunction, num is 500
In anotherFunction, num is 20
Back in main, num is still 500

Even though there are two variables named num, the program can only “see” one of them at a time because they are in different functions. When the program is executing in main, the num variable defined in main is visible. When anotherFunction is executing, its local variable named num is visible, so the variables defined in main is hidden.

Figure 6-13 Illustrates the closed nature of the two functions. The boxes represent the scope of the variables.

Figure 6-13