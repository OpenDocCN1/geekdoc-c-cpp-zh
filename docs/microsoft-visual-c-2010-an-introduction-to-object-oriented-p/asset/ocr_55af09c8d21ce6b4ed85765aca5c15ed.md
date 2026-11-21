When you call a method that contains default parameters, you can always choose to write a method call that provides a value for every parameter. However, if you omit an argument when you call a method that has default parameters, then you must do one of the following:

+   - You must leave out all unnamed arguments to the right of the last argument you use.
+   - You can name arguments.

# Leaving Out Unnamed Arguments

When you call a method with optional parameters (and you are using unnamed arguments), you must leave out any arguments to the right of the last one you use. In other words, as soon as you leave out an argument, you must leave out all the arguments that would otherwise follow.

For example, assume you have declared a method as follows:

```
public static void Method1(int a, char b, int c = 22,
double d = 33.2)
```

Table 8-3 shows some legal and illegal calls to this method.

| Call to Method1() | Explanation |
|---|---|
| Method1(1, 'A', 3, 4.4); | Valid. The four arguments are assigned to the four parameters. |
| Method1(1, 'K', 9); | Valid. The three arguments are assigned to a, b, and c in the method, and the default value of 33.2 is used for d. |
| Method1(5, 'D'); | Valid. The two arguments are assigned to a and b in the method, and the default values of 22 and 33.2 are used for c and d, respectively. |
| Method1(1); Method1(); | Invalid. Method1() requires at least two arguments. Invalid. Method1() requires at least two arguments. |
| Method1(3, 18.5); | Invalid. The first argument, 3, can be assigned to b, but the second argument must be type char. |
| Method1(4, 'R', 55.5); | Invalid. The first argument, 4, can be assigned to a, and the second argument, 'R', can be assigned to b, but the third argument must be type int. You cannot "skip" parameter c, use its default value, and assign 55.5 to parameter d. |

Table 8-3 Examples of legal and illegal calls to Method1()