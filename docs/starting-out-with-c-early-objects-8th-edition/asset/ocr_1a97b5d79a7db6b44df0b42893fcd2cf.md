# Creating a User-Controlled for Loop

In Program 5-7 we allowed the user to control how many times a while loop should iterate. This can also be done with a for loop by having the user enter the final value for the counter variable. The following program segment illustrates this.

```
// Get the final counter value
cout << "How many times should the loop execute? ";
cin >> finalValue;

for (int num = 1; num <= finalValue; num++)
{
    // Statements in the loop body go here.
}
```

# Using Multiple Statements in the Initialization and Update Expressions

It is possible to execute more than one statement in the initialization expression and the update expression. When using multiple statements in either of these expressions, simply separate the statements with commas. For example, look at the loop in the following code, which has two statements in the initialization expression.

```
for (int x = 1, y = 1; x <= 5; x++)
{
    cout << x << " plus " << y << " equals " << (x + y) << endl;
}
```

The loop's initialization expression is

```
int x = 1, y = 1
```

This defines and initializes two int variables, x and y. The output produced by this loop is:

```
1 plus 1 equals 2
2 plus 1 equals 3
3 plus 1 equals 4
4 plus 1 equals 5
5 plus 1 equals 6
```

We can further modify the loop to execute two statements in the update expression. Here is an example:

```
for (int x = 1, y = 1; x <= 5; x++, y++)
{
    cout << x << " plus " << y << " equals " << (x + y) << endl;
}
```

The loop's update expression increments both the x and y variables.

```
x++, y++
```

The output produced by this loop is:

```
1 plus 1 equals 2
2 plus 2 equals 4
3 plus 3 equals 6
4 plus 4 equals 8
5 plus 5 equals 10
```