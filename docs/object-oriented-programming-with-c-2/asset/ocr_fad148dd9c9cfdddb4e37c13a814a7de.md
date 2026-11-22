```
if (a > b)
{
    if (a > c)
        largest = a;
    else
        largest = c;
}
else
{
    if (b > c)
        largest = b;
    else
        largest = c;
}
cout << "a = " << a << "b = " << b << "c = " << c << endl;
cout << "Largest = " << largest;
return 0;
}
```

# Input-Output:

```
Enter three numbers
3
4
5
a = 3b = 4c = 5
Largest = 5
```

# 5.5 The else-if Ladder

The else-if ladder helps select one out of many alternative blocks of statements for execution depending on the mutually exclusive conditions. The syntax of the else-if ladder is as follows:

```
if (test-expression1)
{
    statements-1;
}
else if (test-expression2)
{
    statements-2;
}
else if (test-expression3)
{
    statements-3;
}
:
else if (test-expression-n)
{
    statements-n;
}
```