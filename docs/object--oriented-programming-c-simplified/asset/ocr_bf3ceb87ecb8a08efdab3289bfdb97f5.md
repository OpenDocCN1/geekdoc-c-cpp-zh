```
cout<< "Value of y := "<< y << endl;
cout<< "Value of s := "<< s << endl;
}
OUTPUT :
Value of x := 10
Value of y := 2.34
Value of s := NMIMs UNIVERSITY
```

![](bbox=[0.26, 0.32, 0.74, 0.43])

Figure 2.14. Output screen of program 2.5.

EXPLANATION : In the program we have declared 3 variables x, y, and s of type int, float and char* type. Note y has the value 2.34f and not 2.34. Suffix f or F after the floating point number makes it a float number. If not written number is considered as double. Displaying variables value is very simple as can be seen in the code. Simply write it as cout << variable_name. Again for concatenation simply use << before and after any variable as cout << "x=" << x << endl; Variables declared but not initialized contains garbage value.

```
/*PROG 2.6 WORKING WITH VARIABLES VER 2*/
#include <iostream.h>
void main()
{
    int x(10);
    float f(23.34);
    char ch('P');
    cout<< "x="<< x << endl;
    cout<< "f="<< f << endl;
    cout<< "ch="<< ch << endl;
}
OUTPUT :
x=10
f=23.34
ch=P
```