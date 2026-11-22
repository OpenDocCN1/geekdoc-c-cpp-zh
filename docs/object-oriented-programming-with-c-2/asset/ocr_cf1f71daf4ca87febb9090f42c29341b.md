# 11.8.3 Pointers to Functions

In the case of arrays, we know that name of an array gives its base address (address of the first location) and thus acts as a pointer to the first location of the array. This is true even in the case of functions. Name of a function also gives its starting address. Thus, we can use a pointer to invoke a function before which the pointer has to be declared appropriately and assigned the address of the function.

The syntax of declaring a pointer to a function is as follows:

```
data_type (*variable_name) (argument_types);
```

variable_name is declared to be a pointer to a function, which returns a value of type data-type.

# EXAMPLE

```
int (*fnp) (int, int);
```

fnp is declared to be a pointer to a function, which takes two arguments of int type and returns a value of type int. fnp can now be assigned the address of a function returning a value of int type.

```
int sum(int, int);
```

```
fnp = sum;
```

fnp now points to the function sum().

# Program 11.16 To Illustrate Pointers to Functions

```
#include <iostream.h>
int sum(int, int);
int main(void)
{
   int a, b, s, (*fnp)(int, int);
   cout << "Enter Two numbers \n";
   cin >> a >> b;
   cout << "a = " << a << " b = " << b << "\n";
   fnp = sum;
   s = (*fnp)(a, b);
   cout << "sum = " << s;
   return 0;
}
int sum(int a, int b)
{
   int s;
   s = a + b;
   return s;
}
```

# Input-Output:

```
Enter two numbers
4 6
a = 4 b = 6
sum = 10
```