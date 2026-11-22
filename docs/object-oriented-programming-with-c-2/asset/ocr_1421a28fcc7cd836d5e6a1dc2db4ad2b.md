The program is to display the strings data encapsulation, inheritance and polymorphism on the screen.

# Program 2.2

```
// To find the area of a triangle
#include <iostream.h>

int main(void)
{
    int base, height;
    float area;

    cout << "Enter base \n";
    cin >> base;
    cout << "Enter height \n";
    cin >> height;

    area = 0.5 * base * height;

    cout << "Area =" << area;

    return 0;
}
```

The program is to accept the values of base and height of a triangle and calculate its area and display it.

# 2.4 The Input and Output Statements (cin and cout)

# 2.4.1 The cin Statement

The cin is the input statement. The syntax of the statement is as follows:

```
cin >> variable;
```

The statement is used to accept the value of the variable. The symbol >> is called the insertion operator.

# EXAMPLE

```
int b;
```

The statement cin >> b; accepts a value to the variable b.

If we have more than one variable the values for the variables can be accepted with the single cin statement preceding each variable by the insertion operator.

The statement cin >> a >> b; accepts the values of the variables a and b.