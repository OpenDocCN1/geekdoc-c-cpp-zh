# Input-Output :

Enter the value of a
4
Enter the value of b
8
The value of a = 4
The value of b = 8
The sum of a and b = 12

# Explanation

In Program 14.9, the member function sum( ) is to find the sum of two objects of the class integer. After adding the member data of the object, which is passed as the argument, to the member data x in the function, we have used the expression integer(x) as part of the return statement. Here an object is constructed with the member data value x and it is returned to the calling program.

In the main( ), the statement c = a.sum(b) ; invokes the sum( ) member function of the class, in which the sum of a and b is found out. The new object created by the function is collected by the object c.

# Program 14.10 To Return an Object Using a Constructor

```
#include <iostream.h>
class measure
{
private:
    int feet;
    float inches;
public:
    measure();
    measure(int, float);
    void get();
    void display();
    measure sum(measure&);
};
measure :: measure()
{
    feet = inches = 0;
}
measure :: measure(int f, float i)
{
    feet = f;
    inches = i;
}
```