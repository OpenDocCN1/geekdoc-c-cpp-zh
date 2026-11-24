```
3! = 6
4! = 24
5! = 120
6! = 720
7! = 5040
8! = 40320
9! = 362880
10! = 3628800
```

The fact that the `factorial()` function includes a call to itself makes this function recursive. When the function is called to calculate the factorial of 3, the value of the formal parameter `n` is set to 3. Because this value is not zero, the following program statement

```
result = n * factorial (n - 1);
```

is executed, which, given the value of `n`, is evaluated as

```
result = 3 * factorial (2);
```

This expression specifies that the `factorial()` function is to be called, this time to calculate the factorial of 2. Therefore, the multiplication of 3 by this value is left pending while `factorial(2)` is calculated.

Even though you are again calling the same function, you should conceptualize this as a call to a separate function. Each time any function is called in C—be it recursive or not—the function gets its own set of local variables and formal parameters with which to work. Therefore, the local variable `result` and the formal parameter `n` that exist when the `factorial()` function is called to calculate the factorial of 3 are distinct from the variable `result` and the parameter `n` when the function is called to calculate the factorial of 2.

With the value of `n` equal to 2, the `factorial()` function executes the statement

```
result = n * factorial (n - 1);
```

which is evaluated as

```
result = 2 * factorial (1);
```

Once again, the multiplication of 2 by the factorial of 1 is left pending while the `factorial()` function is called to calculate the factorial of 1.

With the value of `n` equal to 1, the `factorial()` function once again executes the statement

```
result = n * factorial (n - 1);
```

which is evaluated as