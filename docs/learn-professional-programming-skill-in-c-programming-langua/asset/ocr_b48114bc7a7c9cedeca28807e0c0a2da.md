# Program # 15

```
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
int n;
n = 1450;
n = n >> 4;
cout<<"n = "<<n;
getch();
return 0;
}
```

The output of the above program is 90 because in this case the right side operand of the bitwise right shift operator is 4 that performed division four times and the right shift operator divided the left side operand by 2 four times and produced the output 90.

# Bitwise Left Shift Operator

This operator is represented by << operator and it takes two operands, one on each side. The bitwise left shift operator shifts each bit in the left side operand toward the left. The number of positions the bits to be shifted toward the left depends on the right side operand value for example, if value of the right side operand is 1 then the bits in the left side operand will be shifted one position towards the left, if value of the right side operand is 2 then the bits in the left side operand will be shifted two positions towards the left and so on. Following is the general syntax of the bitwise left shift operator.

```
Operand1 << Operand2
```

In the above syntax of the bitwise left shift operator the Operand1 indicates the first or the left side operand and the Operand2 indicates the second or the right side operand. Following is the example of the bitwise left shift operator:

```
50<<1
25<<2
```