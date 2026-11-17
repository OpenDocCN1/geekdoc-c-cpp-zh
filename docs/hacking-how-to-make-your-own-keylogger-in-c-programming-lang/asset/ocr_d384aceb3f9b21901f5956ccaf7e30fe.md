```
WILLIAMS, LING/
{
cout << "Enter value for a or enter -1 to exit: ";
cin >> a;
cout << "Enter value for b or enter -1 to exit: ";
cin >> b;

if (a > b)
{
cout << "A is greater than B";
}
else if (a == b)
{
cout << "A is equal to B";
}
else if (a == -1 || b == -1)
break;
else
{
cout << "A is less than B";
}
```

It can be seen that the **while** statement is placed just before the lines of code in which repetitive evaluation is required, the user input inclusive (Cin and Cout statements). After the **while**, there is always a parenthesis which holds things