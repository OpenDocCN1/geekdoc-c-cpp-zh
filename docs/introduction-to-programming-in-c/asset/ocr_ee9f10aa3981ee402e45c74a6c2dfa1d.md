```
cout << "When finished, hit <EOF> followed by <Enter>"
     << "twice" << endl;
while (cin >> x, !cin.eof() && cin.good())
{
    sum += x;
    cout << "Current sum " << sum << endl;
}
cout << "The sum is " << sum << endl;
return EXIT_SUCCESS;
}
```

Please enter your integer numbers and hit the <Enter> button after each.
0
When finished, hit <EOF> followed by <Enter> twice
123
Current sum 123
234
Current sum 357
345
Current sum 702
^Z
^Z
The sum is 702

The following version of the program shows the updated source code with the fence-posting cout>> statements removed, and with the anticipated answers produced. The fence-posting cout statements need not be deleted, as they were in this case. They could have been commented out, or they could have been included within conditional compile code. (Conditional compile code is a feature of the C language, which was grandfathered into C++. It is discussed in section 12.7 as a tool of program abstraction.)

```
// This program finds the sum of the user's input list of numbers.
#include <iostream>
#include <cstdlib>
using namespace std;

int main() {
    int x, sum = 0; // initialize value of factorial
    cout << "Please enter your integer numbers "
         << "and hit the <Enter> button after each."
         << endl;
    while (cin >> x, !cin.eof() && cin.good())
```