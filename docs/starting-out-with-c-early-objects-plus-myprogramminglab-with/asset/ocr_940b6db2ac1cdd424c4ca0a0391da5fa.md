Each byte of memory has a unique address. A variable's address is the address of the first byte allocated to that variable. Suppose that the following variables are defined in a program:

```
char letter;
short number;
float amount;
```

Figure 10-1 illustrates how they might be arranged in memory and shows their addresses.

# Figure 10-1

![](bbox=[0.152, 0.281, 0.844, 0.383])

In Figure 10-1, the variable letter is shown at address 1200, number is at address 1201, and amount is at address 1203.

The addresses of the variables shown in Figure 10-1 are somewhat arbitrary and are used for illustrative purposes only. In fact, most compilers allocate space in such a way that individual variables are always assigned even addresses. This is because current computer hardware can access data that resides at even addresses faster than data that resides at odd addresses.

C++ has an address operator & that can be used to retrieve the address of any variable. To use it, place it before the variable whose address you want. Here is an expression that returns the address of the variable amount:

```
&amount
```

And here is a statement that displays the variable's address to the screen:

```
cout << long(&amount);
```

By default, C++ prints addresses in hexadecimal. Here we have used a function-style cast to long to make the address print in the usual decimal format. Program 10-1 demonstrates the use of the address operator to display addresses of variables.

# Program 10-1

```
1 // This program uses the & operator to determine a
2 // variable's address.
3 #include <iostream>
4 using namespace std;
5
6 char letter;
7 short number;
8 Float amount
```