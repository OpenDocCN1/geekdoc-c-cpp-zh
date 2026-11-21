14. How many catch blocks might follow a try block within the same method?

+   a. only one
+   b. any number as long as it is greater than zero
+   c. any number as long as it is greater than one
+   d. any number, including zero or one

15. Consider the following try block. If x is 15, what is the value of a when this code completes?

```
try
{
    a = 99;
    if(x > 10)
        throw(new Exception());
    a = 0;
    ++a;
}
```

+   a. 0
+   b. 1
+   c. 99
+   d. undefined

16. Consider the following catch blocks. The variable b has been initialized to 0. If a DivideByZeroException occurs in a try block just before this catch block, what is the value of b when this code completes?

```
catch (DivideByZeroException e)
{
    ++b;
}
catch (Exception e)
{
    ++b;
}
```

+   a. 0
+   b. 1
+   c. 2
+   d. 3

17. Consider the following catch blocks. The variable c has been initialized to 0. If an IndexOutOfRangeException occurs in a try block just before this catch block, what is the value of c when this code completes?