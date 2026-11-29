# Result of Program 2.2

quotient = 7 remainder = 9

# How does the program work?

In the declaration part, we have declared div as a function passing two pointer variables and getting back void. We call div(&var1, &var2). We don't pass the values, but reference to the values. We actually pass the address of var1 & var2 to function div. Thus we are calling the function by reference.

The function div receives the reference i.e. addresses of var1 & var2.

```
px = &var1;
py = &var2;
```

px points to var1 and py points to var2. Hence *px gets the value of var1 and *py gets the value of var2. Now the contents of *px and *py i.e. var1 and var2 are copied to temp1 and temp2 respectively.

We divide temp1 by temp2 and place the result in variable *px whose address is known to both main and the function div. In the main function the address corresponds to var1 and in the function div corresponds to *px. Therefore the address of quotient is returned to the main function indirectly. Similarly *py contains the remainder. It will be stored in var2 through the reference. Thus, the values of quotient and remainder are stored in locations &var1 and &var2 of the main function. Thus &var1 and &var2, after execution of the function div contain the quotient and remainder respectively. Thus, we have indirectly returned two values to main function through call by reference.

The function declaration indicates that there is a function div, which returns nothing. It passes two pointers to integers. The arguments are declared as int* and int* to indicate that they are pointers to integers. They also indicate that addresses of two integers are to be passed while calling the function. The function declarator before the function body should match the prototype.

There is a close relationship between arrays and pointers in C++. Suppose we have declared an array of 100 elements of the data type double: double a[100];

The elements of the array can be referred to in the program as a[0] ... a[99]. When the program is compiled, the compiler does not save the addresses of all the elements, but only the address of the first element, a[0]. When the program needs to access any element, a[i], it calculates its address by adding i units to the address of a[0]. The number of bytes in each 'unit' is, in our example, equal