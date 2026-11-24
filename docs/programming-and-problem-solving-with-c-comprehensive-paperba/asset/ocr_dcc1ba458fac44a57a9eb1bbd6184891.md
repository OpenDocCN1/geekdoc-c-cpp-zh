initially is 0. Scan the expression from left to right. At each opening parenthesis, add 1 to the magic number; at each closing parenthesis, subtract 1. At the final closing parenthesis, the magic number should be 0. For example,

```
if (((total/scores) > 50) && ((total/(scores - 1)) < 100))
0   1   2   3   2   3   4   3   2   1   0
```

+   3. Don't use <= to mean “less than or equal to”; only the symbol <= works for this purpose. Likewise, => is invalid for “greater than or equal to”; you must use >= for this operation.

+   4. In an If statement, remember to use a { } pair if the then-clause or else-clause is a sequence of statements. Also, be sure not to put a semicolon after the right brace.

+   5. Echo print all input data. By doing so, you know that your input values are what they are supposed to be.

+   6. Test for bad data. If a data value must be positive, use an If statement to test the value. If the value is negative or 0, an error message should be printed; otherwise, processing should continue. For example, the following code segment tests whether three test scores are less than 0 or greater than 100:

```
dataOK = true;
if (test1 < 0 || test2 < 0 || test3 < 0)
{
    cout << "Invalid Data: Score(s) less than zero." << endl;
    dataOK = false;
}
if (test1 > 100 || test2 > 100 || test3 > 100)
{
    cout << "Invalid Data: Score(s) greater than 100." << endl;
    dataOK = false;
}
```

These If statements test the limits of reasonable scores, and the rest of the program continues only if the data values are reasonable.

+   7. When an If statement is inadvertently applied to an int value, it returns true if the value is nonzero and false otherwise. The compiler does not report this result as an error.

+   8. Take some sample values and try them by hand as we did for the BMI program. (There’s more on this method in Chapter 6.)

+   9. If your program reads data from an input file, it should verify that the file was opened successfully. Immediately after the call to the open function, an If statement should test the state of the file stream.

+   10. If your program produces an answer that does not agree with a value you’ve calculated by hand, try these suggestions:
+   a. Redo your arithmetic.
+   b. Recheck your input data.
+   c. Carefully go over the section of code that does the calculation. If you’re in doubt about the order in which the operations are performed, insert clarifying parentheses.
+   d. Check for integer overflow. The value of an int variable may have exceeded INT_MAX in the middle of a calculation. Some systems give an error message when this happens, but most do not.
+   e. Check the conditions in branching statements to be sure that the correct branch is taken under all circumstances.