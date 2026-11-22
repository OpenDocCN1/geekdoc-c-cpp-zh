Here, ++ has been suffixed to the variable a. As a result, the value of a is assigned to b and then a gets incremented, that is, assignment precedes incrementation. Now, consider the statement :

```
b = ++a;
```

Here, ++ has been prefixed to the variable a. As a result, a gets incremented first and then it is assigned to the variable a, that is, incrementation precedes assignment.

Similar arguments hold good with respect to decrement operator -- also. The working of Increment and decrement operators is shown in Table 4.8.

| Operator | Example | New value of a |
|---|---|---|
| ++ | a++ | a = 7 |
| | ++a | a = 7 |
| -- | a-- | a = 5 |
| | --a | a = 5 |

```
Program 4.7 To Illustrate Increment Operators and Decrement Operators [++, --]
#include <iostream.h>
int main(void)
{
 int a = 10, b;
 cout << "a = " << a << endl;
 a++;
 cout << "After a++; a = " << a << endl;
 ++a;
 cout << "After ++a; a = " << a << endl;
 b = a++;
 cout << "After b = a++; << " b = " << b << " a = " << a << endl;
 b = ++a;
 cout << "After b = ++a; << " b = " << b << " a = " << a << endl;
 a--;
 cout << "After a--; << "a = " << a << endl;
 --a;
 cout << "After --a; << "a = " << a << endl;
 b = a--;
 cout << "After b = a--; << " b = " << b << " a = " << a << endl;
 b = --a;
 cout << "After b = --a; << " b = " << b << " a = " << a << endl;
 return 0;
}
```

Input-Output:
a = 10
After a++; a = 11
After ++a; a = 12