```
/* PROG 8.32 DEMO OF TYPE CONVERSION, CLASS TO FLOAT */
#include <iostream.h>
#include <conio.h>
class circle
{
    float rad;
public :
    circle(float x)
    {
        rad = x;
    }
    operator double()
    {
        return 3.14 * rad * rad;
    }
};
void main()
{
    circle d(4.5);
    double area=d;
    clrscr();
    cout << "<*Area of circle - *< <area< <endl;
    getch();
}
```

OUTPUT :
Area of circle - 63.585

EXPLANATION : This program is similar to the earlier one. Here we written operator double function which will be called automatically when we try to assign an object of demo class to a variable of type double. The operator double ( ) uses the rad data member and returns area of the circle, which is assigned to variable area of type double.

```
/* PROG 8.33 DEMO OF TYPE CONVERSION, CLASS TO CHAR */
#include <iostream.h>
#include <conio.h>
```