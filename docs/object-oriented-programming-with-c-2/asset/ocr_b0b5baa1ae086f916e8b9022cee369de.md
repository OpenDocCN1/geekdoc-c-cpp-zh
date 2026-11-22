+   - Types of the actual arguments should be compatible with those of the formal arguments.
+   - We can even pass constants as actual arguments. That is, largest( 3, 6, 7 ); is a valid function call .

# 7.6 Functions with Arguments and Return Value

Suppose f() is a function which requires arguments to be passed and also returns a value to its calling program. The prototype of the function would be as follows:

```
data-type f(arguments);
```

The function definition will have the form:

```
data-type f(arguments)
{
variables
statements
return (Expression);
}
```

The call to the function f() would be like a variable (part of an expression) as shown hereinafter.

```
void fn()
{
variable = f(actual-arguments);
}
```

where fn() is the calling function for the function f().

Since the function f() requires arguments and also returns a value back to its calling program, there is two-way data communication between the calling function and the function f(). Program 7.3 uses a function which requires arguments and returns a value to its calling program.

Program 7.3 To Illustrate a Function with Arguments and Return Value

```
#include <iostream.h>
int largest( int a, int b, int c );

int main(void)
{

int a, b, c, lar;
int x, y, z;

cout << "Enter values of a, b and c" << endl;
cin >> a >> b >> c;
lar = largest( a, b, c );
cout << " Largest = " << lar;

cout << " Enter values of x, y and z " << endl;
cin >> x >> y >> z;
lar = largest( X, y, z );
```