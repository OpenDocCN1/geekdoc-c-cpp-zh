called from any function of the program by passing arguments or parameters. Each macro must return a single value to its calling location. Following are some programming examples of macros definition:

# Program # 5

Write a program that returns an absolute value through a macro for example, if we give a negative value to a macro then macro function returns it positive.

# Program

```
#include<iostream>
#include<conio.h>
#define ABSOLUTE(x) ((x > 0) ? x : (x * (-1)))
using namespace std;
int main( )
{
int x;
cout<<"Enter value =";
cin>>x;
cout<<ABSOLUTE(x);
getch();
return 0;
}
```

The above program has a macro ABSOLUTE that takes a single argument. When we pass a value to ABSOLUTE macro then it checks the value, if it is positive then it retunes the value to the calling point and if it is negative then it multiplies that value by –1 and returns the positive value to the calling point.

# Program # 6

Write a program that finds the largest value between the two numbers using a macro function.