# LISTING 6.16 IncrementWithPassByReference.cpp

```
#include <iostream>
using namespace std;

void increment(int& n)
{
    n++;
    cout << "n inside the function is " << n << endl;
}

int main()
{
    int x = 1;
    cout << "Before the call, x is " << x << endl;
    increment(x);
    cout << "After the call, x is " << x << endl;

    return 0;
}
```

![](bbox=[0.21, 0.39, 0.9, 0.46])

Invoking increment(x) in line 14 passes the reference of variable x to the reference variable n in the increment function. Now n and x are the same, as shown in the output. Incrementing n in the function (line 6) is the same as incrementing x. So, before the function is invoked, x is 1, and afterward, x becomes 2.

Pass-by-value and pass-by-reference are two ways of passing arguments to the parameters of a function. Pass-by-value passes the value to an independent variable and pass-by-reference shares the same variable. Semantically pass-by-reference can be described as pass-by-sharing.

Now you can use reference parameters to implement a correct swap function, as shown in Listing 6.17.

# LISTING 6.17 SwapByReference.cpp

```
#include <iostream>
using namespace std;

// Swap two variables
void swap(int& n1, int& n2)
{
    cout << "\tInside the swap function" << endl;
    cout << "\tBefore swapping n1 is " << n1 <<
    " n2 is " << n2 << endl;

    // Swap n1 with n2
    int temp = n1;
    n1 = n2;
    n2 = temp;

    cout << "\tAfter swapping n1 is " << n1 <<
    " n2 is " << n2 << endl;
}
```