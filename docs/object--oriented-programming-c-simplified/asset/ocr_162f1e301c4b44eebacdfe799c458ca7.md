# # Bitwise XOR (^)

This operator takes at least two bits (may be more than two). If number of 1's are odd then result is 1 else result is 0.

# Table 3.9 : Truth Table of Bitwise XOR

| First bit | Second bit | Result |
| :--- | :--- | :--- |
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

```
/*PROG 3.18 DEMO OF BITWISE OPERATOR ^(XOR)*/
#include<iostream.h>
void main ( )
{
int a,b;
a=5;b=6;
int c = a^b;
cout << "The value of c :=" << c << endl;
}
OUTPUT :
The value of c := 3
```

![](bbox=[0.31, 0.57, 0.68, 0.66])

# Figure 3.18. Output screen of program.

EXPLANATION : Binary values of a = 5 is 0101 and b = 6 is 0110 XOR of these two values is performed as follows :

```
0 1 0 1
0 1 1 0
-------
0 0 1 1
(output in c will be 3 in decimal)
```

If odd number of 1's are there output will be one otherwise output will be 0 using XOR operator.