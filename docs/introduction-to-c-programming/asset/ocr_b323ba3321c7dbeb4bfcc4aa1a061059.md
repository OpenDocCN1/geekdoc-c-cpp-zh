You should use floating point values as the basis of loops with great caution because of the potential problems with round-off errors. Equality-based comparisons, like count == 31.4 should always be avoided.

The various values that control the `for` do not have to be constants; they can be under user control:

forLoopEx3.cpp

```
// for Loop Example 3

#include <iostream>

int main () {
  int counter, startvalue, endvalue;

  cout << "for Loop Example 3" << endl << endl;

  cout << "Enter Starting value: ";
  cin >> startvalue;

  cout << "Enter Ending value: ";
  cin >> endvalue;

  for (counter=startvalue; counter <= endvalue; counter++)
    cout << counter << endl;

  return 0;
}
```