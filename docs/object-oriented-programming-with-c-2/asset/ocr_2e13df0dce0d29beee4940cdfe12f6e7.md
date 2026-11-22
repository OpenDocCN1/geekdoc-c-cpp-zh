The call to the function f() would be like an independent statement:

```
void fn()
{
f(actual-arguments);
}
```

where fn() is the calling function for the function f().

Since the function f() requires arguments to be passed from the calling function fn() and does not return any value back to it, there is one-way data communication between the function f() and its calling function, i.e., from fn() to f() only.

Program 7.2 uses a function which requires arguments but does not return any value.

# Program 7.2 To Illustrate a Function with Arguments and No Return Value

```
#include <iostream.h>
void largest(int a, int b, int c);
int main(void)
{
int a, b, c;
int x, y, z;
cout << "Enter values of a , b and c" << endl;
cin >> a >> b >> c;
largest(a, b, c);
cout << "Enter values of x , y and z" << endl;
cin >> x >> y >> z;
largest(x, y, z);
return 0;
}
void largest(int a, int b, int c)
{
int l;
l = a;
if (b > l)
l = b;
if (c > l)
l = c;
cout << "Largest = " << l;
}
```

# Input-Output:

Enter values of a , b and c
5
6
7
Largest = 7