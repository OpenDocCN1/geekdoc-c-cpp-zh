Here, a and b are sent as arguments, and x and y are parameters which will hold values of a and b to perform required operation inside function.

+   - Function body : is he part where the code statements are written.

# # Declaring, Defining and Calling Function

Function declaration, is done to tell the compiler about the existence of the function. Function's return type, its name & parameter list is mentioned. Function body is written in its definition. Lets understand this with help of an example.

> Return type defines and constrains the data type of the value returned from a subroutine or method.

```
#include < iostream>

using namespace std;

int sum (int x, int y); //declaring function

int main()
{

int a = 10;

int b = 20;

int c = sum (a, b); //calling function

cout <<< c;
}

int sum (int x, int y) //defining function
{

return (X + y);
}
```

Here, initially the function is declared, without body. Then inside main () function it is called, as the function returns summation of two values, hence z is there to store the value of sum. Then, at last, function is defined,