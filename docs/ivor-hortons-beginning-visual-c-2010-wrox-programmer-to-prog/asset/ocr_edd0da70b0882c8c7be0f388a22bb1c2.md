```
<< pdo_it(product(3, pdo_it(4, 5)), 6); // Call thru a pointer,
cout << endl; // twice
return 0;
}
// Function to multiply two values
long product(long a, long b)
{
return a*b;
}
// Function to add two values
long sum(long a, long b)
{
return a + b;
}
code snippet Ex6_01.cpp
```

This example produces the output:

```
3*5 = 15
3*(4 + 5) + 6 = 33
```

# How It Works

This is hardly a useful program, but it does show very simply how a pointer to a function is declared, assigned a value, and subsequently used to call a function.

After the usual preamble, you declare a pointer to a function, pdo_it, which can point to either of the other two functions that you have defined, sum() or product(). The pointer is given the address of the function product() in this assignment statement:

```
pdo_it = product;
```

You just supply the name of the function as the initial value for the pointer, and no parentheses or other adornments are required. The function name is automatically converted to an address, which is stored in the pointer.

The function product() is called indirectly through the pointer pdo_it in the output statement.

```
cout << endl
<< "3*5 = " << pdo_it(3, 5); // Call product thru a pointer
```

You use the name of the pointer just as if it was a function name, followed by the arguments between parentheses exactly as they would appear if you were using the original function name directly.

Just to show that you can do it, you change the pointer to point to the function sum().

```
pdo_it = sum; // Reassign pointer to sum()
```

You then use it again in a ludicrously convoluted expression to do some simple arithmetic: