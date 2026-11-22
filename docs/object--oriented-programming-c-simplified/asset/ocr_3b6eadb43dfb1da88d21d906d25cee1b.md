be incremented by 1 that is y=x++ is equivalent to the following statement :

```
y = x;
x = x++;
```

If we write

```
x = 20;
y = ++x;
```

Then due to pre-increment first x will be incremented by 1 and the same incremented value will be assigned to y. y=++x is equivalent to the following two statement :

![](bbox=[0.28, 0.29, 0.72, 0.33])

Note : There is only ++ operator which is used to increment the value of the operand by one. There is no such operator as ++++ or ++++++ which increment the value by 2 or 3.

Similar to increment operator we have decrement operator (–) which is again may be of two types : pre-decrement operator and post-decrement operator.

```
/*PROG 3.14 DEMO OF ++ OPERATOR VER 3'*/
#include<iostream.h>
void main( )
{
int x,y;
x=10;
y = ++x;
cout<<<"x="<<x<<"y="<<y<<endl;
--x;
cout<<<"x="<<x<<endl;
y--;
cout<<<"y="<<y<<endl;
x=y++;
cout<<<"x="<<x<<"y="<<y<<endl;
y--;
cout<<<"x="<<x<<"y="<<y<<endl;
x=y--;
cout<<<"x="<<x<<"y="<<y<<endl;
}
OUTPUT :
x=11 y=11
x=10
y=10
```