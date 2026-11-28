# Program 5-14 (continued)

```
for (int count = 1; count <= 5; count++)
{
    cin >> number;
    if (number >= 0.0)
    {
        cout << "The square root of " << number << " is "
             << sqrt(number);
    }
    else
    {
        cout << "\n" << number << " is negative. "
             << "I cannot find the square root \n"
             << "of a negative number. The program is terminating.\n";
        break;
    }
}
return 0;
}
```

# Program Output with Example Input Shown in Bold

Enter 5 positive numbers separated by spaces and
I will find their square roots: 12 15 –17 19 31[Enter]

The square root of 12 is 3.4641
The square root of 15 is 3.87298

–17 is negative. I cannot find the square root
of a negative number. The program is terminating.

# Using break in a Nested Loop

In a nested loop, the break statement only interrupts the loop it is placed in. The following program segment displays five rows of asterisks on the screen. The outer loop controls the number of rows, and the inner loop controls the number of asterisks in each row. The inner loop is designed to display 20 asterisks, but the break statement stops it during the 11th iteration.

```
for (row = 0; row < 3; row++)
{
    for (star = 0; star < 20; star++)
    {
        cout << '* ';
        if (star == 10)
            break;
    }
    cout << endl;
}
```

The output of this program segment is

```
**********
**********
**********
```