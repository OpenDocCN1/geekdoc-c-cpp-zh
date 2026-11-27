CONCEPT: Every variable is assigned a memory location whose address can be retrieved using the address operator &. The address of a memory location is called a pointer.

Every variable in an executing program is allocated a section of memory large enough to hold a value of that variable's type. Current C++ compilers that run on PCs usually allocate a single byte to variables of type char, two bytes to variables of type short, four bytes to variables of type float and long, and eight bytes to variables of type double.

Each byte of memory has a unique address. A variable's address is the address of the first byte allocated to that variable. Suppose that the following variables are defined in a program:

```
int letter;
float number;
double amount;
```

Figure 10-1 illustrates how they might be arranged in memory and shows their addresses.

# Figure 10-1

![](bbox=[0.05, 0.63, 0.85, 0.78])

In Figure 10-1, the variable letter is shown at address 1200, number is at address 1201, and amount is at address 1203.

The addresses of the variables shown in Figure 10-1 are somewhat arbitrary, and are used for