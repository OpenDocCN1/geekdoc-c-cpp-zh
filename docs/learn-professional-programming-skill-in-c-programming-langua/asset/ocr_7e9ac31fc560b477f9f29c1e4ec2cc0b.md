In this method of typecasting the target variable must be a pointer variable. Following is its general syntax:

```
Target_pointer_variable = const_cast <data_type>
(Source_variable);
```

# Program # 20

Write a program that changes the constant nature of a variable and modifies its value.

# Program

```
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
    const int x = 10;       //Declare an integer constant variable
    int *p;                 //Declare an integer pointer variable
    p = (int *) &x;         //Store the address of x in pointer variable p
    p = const_cast <int *> (&x);
    *p = *p + 1;
    cout<<"The value of x after modification = "<<*p;
    getch();
    return 0;
}
```

Following would be the output of this program:

The value of x afret modification = 11