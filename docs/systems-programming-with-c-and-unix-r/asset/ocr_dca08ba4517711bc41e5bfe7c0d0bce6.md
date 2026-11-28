without worrying about where they come from). The syntax for them involves pairing up each variable in the list of arguments with a formatting symbol within the quoted string. For the details of this formatting, the reader is encouraged to consult a C programming book or the man page for either function.

# 1.5.2 Basic Arithmetic

The basic arithmetic operations supported in C include addition, subtraction, multiplication, division, and modulus (remainder). Within loops, it is common to increment (add 1 to) or decrement (subtract 1 from) a variable. The operators ++ and -- are provided for this reason. The following code demonstrates the basic arithmetic operations:

```
#include <stdio.h>

int main()
{
    int x,y;
    int r1,r2,r3,r4,r5;

    x=4;
    y=7;
    r1=x+y;
    r2=x-y;
    r3=x/y;
    r4=x*y;
    printf("%d %d %d\n",r1,r2,r3,r4);

    r3++;
    r4--;
    r5=r4/r1;
    printf("%d %d\n",r3,r4,r5);
}
```

The output of executing this code is as follows:

```
11 -3 0 28
1 27 5
```

The modulus operator can be used only on integer variables. All the other arithmetic operators can be applied to all variables.