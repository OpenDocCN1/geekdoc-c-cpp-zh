```
else if (x > 10)
    cout << "Second Output.\n";
else
    cout << "Third Output.\n";
    cout << "End\n";
```

+   10. What would be the output in Self-Test Exercise 9 if the Boolean expression (x > 10) were changed to (x > 100)?

+   11. What output will be produced by the following code, when embedded in a complete program?

```
int x = SOME_CONSTANT;
cout << "Start\n";
if (x < 100)
    cout << "First Output.\n";
else if (x > 100)
    cout << "Second Output.\n";
else
    cout << x << endl;
cout << "End\n";
```

SOME_CONSTANT is a constant of type int. Assume that neither "First Output" nor "Second Output" is output. So, you know the value of x is output.

+   12. Write a multiway if-else statement that classifies the value of an int variable n into one of the following categories and writes out an appropriate message: n < 0 or 0 <= n <= 100 or n > 100

+   13. Given the following declaration and output statement, assume that this has been embedded in a correct program and is run. What is the output? enum Direction { N, S, E, W }; ... cout << W << " " << E << " " << S << " " << N << endl;

+   14. Has the following declaration and output statement, assume that this has been embedded in a correct program and is run. What is the output? enum Direction { N = 5, S = 7, E = 1, W }; ... cout << W << " " << E << " " << S << " " << N << endl;

# The switch Statement

You have seen if-else statements used to construct multiway branches. The switch statement is another kind of C++ statement that also implements