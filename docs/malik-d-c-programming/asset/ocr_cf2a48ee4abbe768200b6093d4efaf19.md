32. How many times will each of the following loops execute? What is the output in each case? (5)

```
a. x = 5; y = 50;
do
{
x = x + 10;
while (x < y);
cout << x << " " << y << endl;
}
```

```
b. x = 5; y = 80;
do
{
x = x * 2;
while (x < y);
cout << x << " " << y << endl;
}
```

```
c. x = 5; y = 20;
do
{
x = x + 2;
while (x > y);
cout << x << " " << y << endl;
}
```

```
d. x = 5; y = 35;
while (x < y)
{
x = x + 10;
cout << x << " " << y << endl;
}
```

```
e. x = 5; y = 30;
while (x < y)
{
x = x * 2;
cout << x << " " << y << endl;
}
```

```
f. x = 5; y = 30;
while (x > y)
{
x = x + 2;
cout << x << " " << y << endl;
}
```

33. Write an input statement validation loop that prompts the user to enter a number less than 20 or greater than 75. (2, 4, 5)

34. Rewrite the following as a for loop: (2, 4)

```
int i = 0, value = 0;
while (i <= 20)
{
if (i % 2 == 0 && i <= 10)
value = value + i * i;
else if (i % 2 == 0 && i > 10)
value = value + i;
else
value = value - i;
i = i + 1;
}
cout << "value = " << value << endl;
```

What is the output of this loop?

35. Write the while loop of Exercise 34 as a do..while loop. (2, 5)