# Listing 2.5 Erroneous Python code for determining if a nonnegative integer n is even.

```
def is_even_incorrect(n):
    if n == 0:
        return True
    else:
        return is_even_incorrect(n - 2)
```

# Listing 2.6 Correct Python code for determining if a nonnegative integer n is even.

```
def is_even_correct(n):
    if n == 0:
        return True
    elif n == 1:
        return False
    else:
        return is_even_correct(n - 2)
```

# 2.6 TESTING

Testing is a fundamental stage in any software development process. In the context of this book its main purpose consists of discovering errors in the code. Testing therefore consists of running the developed software on different instances (i.e., inputs) of a problem in order to detect failures. Novice programmers are strongly encouraged to test their code since the ability to detect and correct errors (e.g., with a debugger) is a basic programming skill. In addition, it teaches valuable lessons in order to avoid pitfalls and code more efficiently and reliably.

Besides checking the basic correctness of the base and recursive cases, when testing recursive code, programmers should pay special attention to possible scenarios that lead to infinite recursions. These usually appear due to missing base cases or by erroneous recursive cases. For example, consider the function in Listing 2.5 whose goal consists of determining whether some nonnegative integer n is even. Both base and recursive cases are correct. Naturally, if a number n is even then so is n - 2, and the function must return the same Boolean value for both integers. Nevertheless, is_even_incorrect only works for even numbers. Let f(n) represent is_even_incorrect(n). A call to f(7) produces the following