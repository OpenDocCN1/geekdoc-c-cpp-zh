addresses, and does not see the symbols directly. Inside a computer's memory, there are only pairs of addresses and values.

The following figure shows the relationships between symbols and addresses:

| source code .c or .h files human readable symbols | executable program computer readable addresses |
|---|---|
| \multicolumn{2}{c}{compiler (e.g., gcc)} |

Consider the following sample code:

```
int a = 5;
double b = 6.7;
char z = 'c';
```

TABLE 2.2: Each symbol corresponds to an address and a value.

| Symbol | Address | Value |
|---|---|---|
| a | 100 | 5 |
| b | 108 | 6.7 |
| z | 124 | 'c' |

The relationship between symbol, address, and value may look something like Table 2.2. A programmer has no control over the addresses. The operating systems (e.g., Linux) and the compilers determine the addresses. Programmers do not need to know the addresses of a, b, or z as long as the following rules are observed:

+   - Each piece of data has a unique address.
+   - The address cannot be zero (NULL) or negative.
+   - The compiler can convert symbols to addresses.

# 2.2 Stack

Computers organize memory into three types: (1) stack memory, (2) heap memory, and (3) program memory. The first two store data and the last stores computer programs. This chapter focuses on stack memory. Heap memory will be explained in Chapter 7. Program memory is managed by the operating systems and thus will not be discussed in this book. Before talking about stack memory, we must first introduce the concept of a stack.

![](bbox=[0.115, 0.662, 0.895, 0.812])

FIGURE 2.1: (a) Pushing and popping data on a stack. (b) The return location is the place where the program continues after the function f1 returns.

Figure 2.1 (a) shows a stack. Adding a number means placing it on the top. Removing a number takes the one from the top. This arrangement is called “last in, first out” (or “first