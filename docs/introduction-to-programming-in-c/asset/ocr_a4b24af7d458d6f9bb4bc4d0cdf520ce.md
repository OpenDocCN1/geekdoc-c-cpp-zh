```
sum += x;
cout << "The sum is " << sum << endl;
return EXIT_SUCCESS;
}
```

Please enter your integer numbers and hit the <Enter> button after each
123
234
345
^Z
^Z
The sum is 702

# C.2.2 The Second Arithmetic Bug

The following program illustrates another bug that produces a product of 0 (zero) in a multiplication. We notice that one of the terms, the variable factorial, is initialized to 1, which is appropriate for a variable that is to retain a running product. However, the output factorial product has a value of 0.

```
// This program finds the factorial of the user's non-negative integer.
#include <iostream>
#include <cstdlib>
using namespace std;

int main ( )
{
    int x;
    int factorial = 1; // initialize value of factorial
    cout << "Please enter a non-negative integer: ";
    cin >> x;
    if ( (cin.eof() ) & & cin.good() ) & & x > 0 )
    {
        (for (int i = 0; i <= x; ++i)
        factorial = i;
        cout << "Value of Factorial is " << factorial << endl;
    }
    else
    {
        if (cin.good() )
        cout << "Invalid input value";
        return EXIT_SUCCESS;
    }
}
```