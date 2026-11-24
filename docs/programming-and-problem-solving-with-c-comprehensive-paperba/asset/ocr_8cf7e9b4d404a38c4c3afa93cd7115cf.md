Until you learn more about the char type in Chapter 10, be careful to compare char values only with other char values. For example, the comparisons

```
'0' < '9'.
```

and

```
0 < 9
```

are appropriate, but

```
'0' < 9
```

generates an implicit type coercion and a result that probably isn't what you expect.

We can use relational operators not only to compare variables or constants, but also to compare the values of arithmetic expressions. In the following table, we compare the results of adding 3 to x and multiplying y by 10 for different values of x and y.

| Value of x | Value of y | Expression | Result |
|---|---|---|---|
| 12 | 2 | x + 3 <= y * 10 | true |
| 20 | 2 | x + 3 <= y * 10 | false |
| 7 | 1 | x + 3 != y * 10 | false |
| 17 | 2 | x + 3 == y * 10 | true |
| 100 | 5 | x + 3 > y * 10 | true |

Caution: It's easy to confuse the assignment operator (=) and the == relational operator. These two operators have very different effects in a program. Some people pronounce the relational operator as "equals-equals" to remind themselves of the difference.

The following program shows the output from comparing five sets of integer values.

```
//************************************************
// This program compares integer values.
//
#include <iostream>
using namespace std;
int main ()
{
   cout << (2 == 2) << endl;
   cout << (3 == 2) << endl;
   cout << (-3 == 2) << endl;
   cout << (-3 == -3) << endl;
   cout << (-3 == -2) << endl;
   return 0;
}
```