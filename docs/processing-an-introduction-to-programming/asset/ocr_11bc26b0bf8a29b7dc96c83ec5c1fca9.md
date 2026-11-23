```
int integer;
```

Let's initialize this variable to 5 so that 5! will be calculated:

```
int integer;
integer = 5;
```

We also need a variable to store the factorial that is being calculated. As we shall see, we need this variable to be initialized to 1.

```
int integer;
integer = 5;

int factorial;
factorial = 1;
```

Next, we need a `for` statement that will count from 1 up to the number for which we are calculating the factorial. To test this counting loop, let's start by displaying in the console the changing value of our counting variable:

```
int integer;
integer = 5;

int factorial;
factorial = 1;

for (int count = 1; count <= integer; count = count + 1)
{
    println(count);
}
```

When we run this program, we see the following output to the console:

+   1
+   2
+   3
+   4
+   5

Our `for` loop is counting from 1 to 5, so it's ready to use for calculating the factorial of 5. Each time the body of the `for` statement is performed, we want to take the value currently stored in `factorial` and multiply this value by the current value of `count`. We'll then take this result and make it the new value of the `factorial` variable.

```
int integer;
integer = 5;
```