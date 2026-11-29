means store address of first element of array*/

/* printing the addresses of elements of array */

for (i = 0; i < 4; i++ )

{

std::cout << "Address of n[" << i << "]
= " << &n[i] << std::endl;

}

return 0;
}

Output
Address of array n = 0xfffe2c0c
Address of n[0] = 0xfffe2c0c
Address of n[1] = 0xfffe2c10
Address of n[2] = 0xfffe2c14
Address of n[3] = 0xfffe2c18

In the above example, we saw that the address of the first element of n and p is the same. We also printed the values of other elements of the array by using (p+1), (p+2) and (p+3).

# Passing the whole Array in Function

In C++, we can pass an element of an array or the full array as an **argument** to a function.

Let's first pass a single array element to a function.

```
```
#include <iostream>

void display(int a)
{
```
```

An *Argument* is a series of statements typically used to persuade someone of something or to present reasons for accepting a conclusion.

![](bbox=[0.0, 0.28, 0.07, 0.56])