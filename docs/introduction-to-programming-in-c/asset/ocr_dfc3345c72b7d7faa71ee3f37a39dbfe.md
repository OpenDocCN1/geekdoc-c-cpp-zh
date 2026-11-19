keyboard, then at the same time press down the Z key, and finally release both keys.) The end-of-file command is a privileged command and testing must be done for it before any other testing is done on the input data. If the user enters the Control-Z command, the user should be released from the program run and returned to the command mode of the system without any further visible program activity.

The second test of the cin object is for good data according to the field type, using the call to cin.good(). This system test is less inclusive because it is oriented primarily toward the validity of numeric data, i.e., int, float, and double. If a non-numeric input value is entered into a field of one of these three types, the program should send the run-time user an error message that invalid data has been entered. Depending upon the circumstances, the program may terminate immediately thereafter or may attempt to allow the user to re-input appropriate data. On the other hand, this test is not necessary for data of type char because all keyboard input data values are acceptable for a char field.

The following example provides sample testing for input to a numeric int data field. Note that the cin object is referred to implicitly in a using statement in this program's global area to illustrate its presence, although it is included in namespace std.

```
#include <iostream>
using namespace std;

int main ()
{ int a;
  cout << "Please enter an integer value: ";
```