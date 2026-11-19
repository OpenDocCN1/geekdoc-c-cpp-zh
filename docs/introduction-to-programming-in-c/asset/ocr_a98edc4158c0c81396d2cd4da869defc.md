may contain clauses other than conditional clauses, so long as the final clause within the scope of the round parentheses is a conditional clause.

```
#include <iostream>
using namespace std;
int main () {
 int io, ct = 0, sum = 0;
 cout << "Enter a list of integers, hitting <Enter> after each." << endl;
 cout << "Enter control-z at the end of the list." << endl;
 while (cin >> io, !cin.eof() && cin.good())
 {
 sum += io;
 ++ct;
 cout << "Running sum = " << sum << " running count = "
 << ct << " running average = " << (double) sum/ct
 << endl; }
 if (!cin.eof())
 cout << "Invalid input" << endl;
 cout << "Program terminating" << endl;
 return 0;
}
```

This display of the program run-time execution shows the results of the user entering the integer values of 1, 2, 3 and 4.

```
Enter a list of integers, hitting <Enter> after each.
Enter control-z at the end of the list.
1
Running sum = 1 running count = 1 running average = 1
2
Running sum = 3 running count = 2 running average = 1.5
3
Running sum = 6 running count = 3 running average = 2
4
Running sum = 10 running count = 4 running average = 2.5
^z
Program terminating
```

After accepting the user’s input on each pass through the header of the while statement, the program completes the test of the conditional clause. If the result of the test has the value true, the program continues to execute the scope of the while statement, where it