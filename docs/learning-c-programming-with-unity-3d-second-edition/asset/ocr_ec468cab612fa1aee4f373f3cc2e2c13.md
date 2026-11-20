The ternary is made of three parts a condition followed by a true statement then a false statement. In practice a ternary is usually used for short statements.

```
int greaterThan(int a, int b)
{
    return a > b ? a : b;
}
Debug.Log("Greater:" + greaterThan(5, 7));
// Greater:7
```

The above code simply returns the value of which int is greater than the other; it's simple and has only one line of code. If a is greater than b, return a; otherwise return b. The code is very simple and elegant and, more important, very hard to break. The above notation becomes less clear if you nest conditions.

```
int greaterThan(int a, int b, int c)
{
    return (a > b) ? ((a > c) ? a : c) : ((b > c) ? b : c);
}
Debug.Log("Greater:" + greaterThan(5, 7, 11));
// Greater:11
```

The above code compares all three values and returns the greatest, though from looking at the code it's not clear that this will do. The parentheses help, but they're not necessary. The above code could look like the following:

```
int greaterThan(int a, int b, int c)
{
    return a > b ? a > c ? a : c : b > c ? b : c;
}
Debug.Log("Greater:" + greaterThan(5, 7, 11));
// Greater:11
```

Even though the above code is perfectly valid, it's less readable.

# 8.3.2 If

Another common strategy to keep code clean is to ignore curly braces {} when an if statement controls only one line of code.

```
if (true)
    Debug.Log("No curly braces needed");
else
    Debug.Log("Doesn't do much for me.");
Debug.Log("done with if.");
```

The above code uses only tabs to determine the execution of each line. You're allowed to omit curly braces {} if each statement is only one line long. This works for a single if statement as well.