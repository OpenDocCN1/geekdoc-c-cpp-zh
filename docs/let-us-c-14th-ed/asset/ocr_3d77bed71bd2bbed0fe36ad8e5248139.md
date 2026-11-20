(c) An operation between an integer and real always yields a real result. In this operation the integer is first promoted to a real and then the operation is performed. Hence the result is real.

I think a few practical examples shown in Figure 2.1 would put the issue beyond doubt.

| Operation | Result | Operation | Result |
| :--- | :--- | :--- | :--- |
| 5 / 2 | 2 | 2 / 5 | 0 |
| 5.0 / 2 | 2.5 | 2.0 / 5 | 0.4 |
| 5 / 2.0 | 2.5 | 2 / 5.0 | 0.4 |
| 5.0 / 2.0 | 2.5 | 2.0 / 5.0 | 0.4 |

Figure 2.1

# # Type Conversion in Assignments

It may so happen that the type of the expression on right hand side and the type of the variable on the left-hand side of an assignment operator may not be same. In such a case, the value of the expression is promoted or demoted depending on the type of the variable on left-hand side of =.

For example, consider the following assignment statements.

```
int i;
float b;
i = 3.5;
b = 30;
```

Here in the first assignment statement, though the expression's value is a float (3.5), it cannot be stored in i since it is an int. In such a case, the float is demoted to an int and then its value is stored. Hence what gets stored in i is 3. Exactly opposite happens in the next statement. Here, 30 is promoted to 30.0 and then stored in b, since b being a float variable cannot hold anything except a float value.

Instead of a simple expression used in the above examples, if a complex expression occurs, still the same rules apply. For example, consider the following program fragment.

```
float a, b, c; int s;
```