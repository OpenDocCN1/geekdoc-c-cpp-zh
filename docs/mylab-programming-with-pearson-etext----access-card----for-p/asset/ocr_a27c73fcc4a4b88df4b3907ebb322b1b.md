The body may be any statement at all. In particular, the body may be a compound statement. This allows us to place several statements in the body of a `for` loop, as shown in Display 3.13.

Thus far, you have seen `for` loops that increase the loop control variable by 1 after each loop iteration, and you have seen `for` loops that decrease the loop control variable by 1 after each loop iteration. There are many more possible kinds of variable updates. The variable can be incremented or decremented by 2 or 3 or any number. If the variable is of type `double`, it can be incremented or decremented by a fractional amount. All of the following are legitimate `for` loops:

```
int n;
for (n = 1; n <= 10; n = n + 2)
    cout << "n is now equal to " << n << endl;
```

```
for (n = 0; n > -100; n = n - 7)
    cout << "n is now equal to " << n << endl;
```

```
for (double size = 0.75; size <= 5; size = size + 0.05)
    cout << "size is now equal to " << size << endl;
```

The update need not even be an addition or subtraction. Moreover, the initialization need not simply set a variable equal to a constant. You can initialize and change a loop control variable in just about any way you wish. For example, the following demonstrates one more way to start a `for` loop:

```
for (double x = pow(y, 3.0); x > 2.0; x = sqrt(x))
    cout << "x is now equal to " << x << endl;
```

# PITFALL Extra Semicolon in a for Statement

Do not place a semicolon after the closing parentheses at the beginning of a `for` loop. To see what can happen, consider the following `for` loop:

```
for (int count = 1; count <= 10; count++);
    cout << "Hello\n";
```

If you did not notice the extra semicolon, you might expect this `for` loop to write Hello10 to the screen ten times. If you do notice the semicolon, you might expect the compiler to issue an error message. Neither of those things happens. If you embed this `for` loop in a complete program, the compiler will not complain. If you run the program, only one Hello10 will be output instead of ten Hello10s. What is happening? To answer that question, we need a little background.

One way to create a statement in C++ is to put a semicolon after something. If you put a semicolon after x++, you change the expression

```
x++
```