```
```cpp
void main()
{
    demo d;
    clrscr();
    for(int i=0; i<5;j++)
    {
        cout<<d[i]<<' ';
    }
    getch();
}
OUTPUT :
1 2 3 4 5
```
```

EXPLANATION : Expression d[i] is interpreted internally as d.operator [](x) . In each iteration of for loop we call the overloaded operator function [ ] and pass the value of 'i' which returns the corresponding array elements. Though d was not array but we have made it to be like array by overloading [ ] subscript operator.

```
```cpp
/*PROG 8.24 OVERLOADING COMMA (,)OPERATOR */

#include <iostream.h>
#include <conio.h>
class demo
{
    int x;
public :
    demo()
    {
    }
    demo(int p)
    {
        x=p;
    }
}
demo operator,(demo d)
{
    demo temp;
    temp.x=x;
    return temp;
}
void show()
{
    cout<<<"x="<<x<<endl;
}
};
```
```