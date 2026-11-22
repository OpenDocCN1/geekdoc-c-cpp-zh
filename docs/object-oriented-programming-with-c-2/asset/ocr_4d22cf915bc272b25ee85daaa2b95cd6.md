```
cout << "Largest = " << lar;
return 0;
}
```

```
int largest(int a, int b, int c)
{
    int largest;
    largest = a;
    if (b > largest)
        largest = b;
    if (c > largest)
        largest = c;
    return (largest);
}
```

**Input-Output:**
Enter values of a, b and c
3
4
5
Largest = 5
Enter values of x, y and z
6
7
8
Largest = 8

# Explanation

In Program 7.3, as in the case of previous programs, the largest() takes three variables a, b and c of int type as formal arguments, and finds the largest of the values collected by the arguments. Unlike in the previous cases, it does not display the largest value, but returns it back to the calling function (main()).

In the main(), the values of variables a, b and c are passed in the first call to the function largest(). Since largest() now returns a value, the function call is used on RHS of an assignment statement as lar = largest(a, b, c); the value returned by the function is collected by the variable lar and it is displayed.

In the second call to the function largest(), the values of x, y and z are passed.

lar = largest(x, y, z);

As a result, the function returns the largest of x, y and z and it is assigned to the variable lar, which is then displayed.

# Points to remember:

+   * A function can not return more than one value. By default, it returns a value of int type.
+   * If a function returns a value then normally the function call would be like a variable. However, if the value being returned is not required, it can even be called an independent statement.