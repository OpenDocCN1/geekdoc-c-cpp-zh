```
num = *intPtr;
```

the variable intPtr has not been assigned any value before we dereference it. Initially, it contains some meaningless value such as 315988, but the computer does not know that it is meaningless. The machine simply accesses memory location 315988 and copies whatever it finds there into num. There is no way to test whether a pointer variable contains an undefined value. The only advice we can give for avoiding this problem is to check the code carefully to make sure that every pointer variable is assigned a value before being dereferenced.

# Testing and Debugging Hints

+   1. Avoid using unnecessary side effects in expressions. The test

```
if ((x = y) < z)
...
```

is less clear and more prone to error than the equivalent sequence of statements

```
x = y;
if (y < z)
...
```

Also, if you accidentally omit the parentheses around the assignment operation, like this:

```
if (x = y < z)
```