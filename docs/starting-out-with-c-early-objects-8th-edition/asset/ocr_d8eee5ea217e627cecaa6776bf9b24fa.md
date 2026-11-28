The first statement defines the variable x (initialized with the value 1) and the second statement defines the variable y. The third statement does two things:

+   - It assigns the value of x to the variable y.
+   - The variable x is incremented.

Because the ++ operator is used in postfix mode, the old value of x (which is 1) is assigned to y before x is incremented. After the statement executes, y will contain 1, and x will contain 2.

Let's look at the same code, but with the ++ operator used in prefix mode:

```
```cpp
int x = 1;
int y;
y = ++x;    // Prefix increment
```
```

In the third statement, the ++ operator is now used in prefix mode, causing variable x to be incremented before the assignment takes place. So, this code will store 2 in y. After the code has executed, x and y will both contain 2.

# Using ++ and -- in Mathematical Expressions

The increment and decrement operators can also be used on variables in mathematical expressions. Consider the following program segment:

```
```cpp
a = 2;
b = 5;
c = a * b++;
cout << a << " " << b << " " << c;
```
```

In the statement c = a * b++, c is assigned the value of a times b, which is 10. The variable b is then incremented. The cout statement will display

```
```
2 6 10
```
```

If the statement were changed to read

```
```cpp
c = a * ++b;
```
```

the variable b would be incremented before it was multiplied by a. In this case c would be assigned the value of 2 times 6, so the cout statement would display

```
```
2 6 12
```
```

You can pack a lot of action into a single statement using the increment and decrement operators, but don't get too tricky with them. You might be tempted to try something like the following, thinking that c will be assigned 11:

```
```cpp
a = 2;
b = 5;
c = ++(a * b);    // Error!
```
```

But this assignment statement simply will not work because, as previously mentioned, the operand of the increment and decrement operators must be an lvalue.