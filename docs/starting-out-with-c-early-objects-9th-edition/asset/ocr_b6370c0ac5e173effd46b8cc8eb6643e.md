On some C++ compilers integer arguments will also work, but since many compilers require that at least the first argument be a double, that is the convention we use in this book. The value returned from the function is always a double number. In this case, 16.0 is returned from pow and assigned to the variable area. This is illustrated in Figure 3-3.

# Figure 3-3

![](bbox=[0.3, 0.21, 0.68, 0.31])

The statement area = pow(4.0, 2) is equivalent to the following algebraic statement: area = 4²

Here is another example of a statement using the pow function. It assigns 3 times 6³ to x:

```
x = 3 * pow(6.0, 3);
```

And the following statement displays the value of 5 raised to the power of 4:

```
cout << pow(5.0, 4);
```

It might be helpful to think of pow as a “black box” that accepts two numbers and then sends a third number out. The number that comes out has the value of the first number raised to the power of the second number, as illustrated in Figure 3-4.

# Figure 3-4

![](bbox=[0.3, 0.6, 0.68, 0.67])

There are some guidelines that should be followed when the pow function is used. First, the program must include the cmath header file. Second, at least the first of the two arguments you pass to the function, if not both, should be a double. Third, because the pow function returns a double value, any variable that value is assigned to should also be a double. For example, in the following statement the variable area should be defined as a double:

```
area = pow(4.0, 2);
```

Program 3-6 solves a simple algebraic problem. It asks the user to enter the radius of a circle and then calculates the area of the circle. The formula is

```
area = πr²
```