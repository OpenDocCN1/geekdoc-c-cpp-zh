+   e. Lifetime
+   f. Automatic variable
+   g. Static variable
+   h. Side effect
+   i. The semantics that specify where we can reference nonlocal identifiers.
+   ii. A variable for which memory is allocated for the duration of the program.
+   iii. When one function affects another function in a manner that isn't defined by their interface.
+   iv. The precedence that a local identifier has over a global identifier with the same name.
+   v. The region of program code where it is legal to reference an identifier.
+   vi. A variable that has memory allocated at block entry and deallocated at block exit.
+   vii. An identifier declared outside of the current block.
+   viii. The period in which an identifier has memory allocated to it.

# 6. Identify the side effect in the following function.

```
int ExamPrep (int param1, int& param2)
{
if (param2 == param1)
return param2;
else if (param2 > param1)
return param1;
else
return param1 * param2;
}
```

# 7. Identify the side effect in the following program (which uses poor style for naming variables).

```
#include <iostream>
using namespace std;

string a;
int w;

bool GetYesOrNo();

int main ()
{
cout << "Enter name:";
cin >> a;
w = 0;
cout << "Is there a weight value?";
if (GetYesOrNo());
{
cout << "Enter weight:";
cin >> w;
}
cout << "Name is " << a << " weight is " << w << endl;
}
```