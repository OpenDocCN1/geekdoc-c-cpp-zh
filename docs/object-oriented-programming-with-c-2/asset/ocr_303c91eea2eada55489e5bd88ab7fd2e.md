# EXAMPLE

```
int area(int length = 4, int breadth = 5);
cout << area();
Here the function area() will operate on the default values 4 and 5.
cout << area(6, 7);
Here the function area() operates on the values 6 and 7 instead of the default values 4 and 5.
```

# Program 7.12 To Illustrate Function Default Arguments

```
#include <iostream.h>
void display(int i = 10, float f = 4.5, char c = 'd');
int main(void)
{
    cout << "Output of the function call display() : " << "\n";
    display();
    cout << "Output of the function call display(3) : " << "\n";
    display(3);
    cout << "Output of the function call display(3, 5.6) : " << "\n";
    display(3, 5.6);
    cout << "Output of the function call display(3, 5.6, 't'):" << "\n";
    display(3, 5.6, 't');
    return 0;
}
void display(int i, float f, char c)
{
    cout<<"i = "<<i << " f = " << f << " c = " << c <<"\n";
}
```

# Input-Output:

Output of the function call display();
i = 10 f = 4.5 c = d
Output of the function call display(3);
i = 3 f = 4.5 c = d
Output of the function call display(3, 5.6);
i = 3 f = 5.6 c = d
Output of the function call display(3, 5.6, 't');
i = 3 f = 5.6 c = t

# Explanation

In Program 7.12, the function display() is defined with three arguments i, f and c of type int, float and char respectively. The arguments are also given default values in the prototype of the function.