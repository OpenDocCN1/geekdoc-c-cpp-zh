In this case, you need to exercise caution as modifications to the state variables supplied within the capture list continue outside the lambda expression.

# Q. Can I use the local variables in a function in a lambda expression?

A. You can pass the local variables in the capture list:

```
[var1, var2, ... varN] (Type& param1, ... ) ( ...expression ; )
```

If you need to capture all variables, you use this syntax:

```
[=] (Type& Param1, ... ) ( ...expression ; )
```

# Workshop

The Workshop provides quiz questions to help you solidify your understanding of the material covered and exercises to provide you with experience using what you've learned. Try to answer the quiz and exercise questions before checking the answers in Appendix E and be certain you understand the answers before continuing to the next lesson.

# Quiz

+   1. How does a compiler recognize the start of a lambda expression?
+   2. How do you pass state variables to a lambda function?
+   3. If you need to supply a return value in a lambda expression, how do you do it?

# Exercises

+   1. Write a lambda binary predicate that helps sort elements in a container in descending order.
+   2. Write a lambda function that, when used in `for_each()`, adds a user-specified value in a container such as a vector.