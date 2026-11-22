```
```cpp
/*PROG 3.6 MAXIMUM OF TWO NUMBERS VER 2*/
#include<iostream.h>
void main( )
{
int a,b;
cout << "<Enter two integer numbers \n";
cin >> a >> b;
(a > b) ? cout << "a < < is equal to " << c < b :(a>b) ?cout << < a
<< "<" is max \n : cout << < b < < " is max\n";
}
OUTPUT :
(First run)
Enter two integer numbers
50 50
50 is equal to 50
(Second run)
Enter two integer numbers
50 67
67 is max
```
```

![](bbox=[0.17, 0.51, 0.47, 0.6])

![](bbox=[0.5, 0.51, 0.83, 0.6])

Figure 3.6. Output screen of first and second run of program.

EXPLANATION : Observe carefully the above program. Nesting of ternary operator (one inside another) is done to achieve the goal. If the first condition fails, then in the colon (:) part we check whether a>b. If this is true then statement after ? (after a>b) executes i.e., in the failure part of the ternary operator we have one more ternary operator. This is known as nesting of ternary operators.

# 3. Logical Operators

Logical operators are used to check logical relation between two expressions. Depending upon the truth or falsehood of the expression they are assigned value1 (true) and 0(false). The expressions may be variables, constants, functions etc. See the table given below :