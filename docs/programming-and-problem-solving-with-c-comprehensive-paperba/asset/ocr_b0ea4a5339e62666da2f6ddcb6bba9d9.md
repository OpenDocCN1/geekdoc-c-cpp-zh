```
case '0': cout << "0ak";
case 'M': cout << "Maple";
default : cout << "Error";
}
```

12. What is output by the following code segment if month contains 8?

```
switch (month)
{
case 1: cout << "January"; break;
case 2: cout << "February"; break;
case 3: cout << "March"; break;
case 4: cout << "April"; break;
case 5: cout << "May"; break;
case 6: cout << "June"; break;
case 7: cout << "July"; break;
case 8: cout << "August"; break;
case 9: cout << "September"; break;
case 10: cout << "October"; break;
case 11: cout << "November"; break;
case 12: cout << "December"; break;
default : cout << "Error";
}
```

13. What is output by the following code segment?

```
outCount = -1;
do
{
inCount = 3;
do
{
cout << outCount + inCount << endl;
inCount--;
} while (inCount > 0);
outCount++;
} while (outCount < 2);
```

14. What is output by the following code segment?

```
for (int outCount = -1; outCount < 2; outCount++)
for (int inCount = 3; inCount > 0; inCount--)
cout << outCount + inCount << endl;
```

15. Rewrite the code segment in Exercise 14 using While loops.

16. What is printed by the following code segment?

```
for (int count = 1; count <= 4; count++)
switch (count)
{
case 4: cout << " cow"; break;
case 2: cout << " now"; break;
case 1: cout << "How"; break;
case 3: cout << " brown"; break;
}
```

17. Write a single simple statement that has the same effect on cout as the code segment in Exercise 16.