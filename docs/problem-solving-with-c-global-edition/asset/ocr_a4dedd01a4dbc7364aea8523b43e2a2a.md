```
{
   cin >> next;
   sum = sum + next;
}
```

Notice that the variable sum is expected to have a value when the following loop body statement is executed:

```
sum = sum + next;
```

Since sum must have a value the very first time this statement is executed, sum must be initialized to some value before the loop is executed. In order to determine the correct initializing value for sum, think about what you want to happen after one loop iteration. After adding in the first number, the value of sum should then equal that number. That is, the first time through the loop the value of sum + next should equal next. To make this true, the value of sum must be initialized to 0.

# Repeat "This Many Times"

A for statement can be used to produce a loop that repeats the loop body a predetermined number of times.

# PSEUDOCODE

Repeat the following this_many times:
Loop_Body

# EQUIVALENT for STATEMENT

```
for (int count = 1; count <= this_many; count++)
    Loop_Body
```

# EXAMPLE

```
for (int count = 1; count <= 3; count++)
    cout << "Hip, Hip, Hurray\n";
```

You can form the product of a list of numbers in a way that is similar to how we formed the sum of a list of numbers. The technique is illustrated by the following code:

```
int product = 1;
for (int count = 1; count <= this_many; count++)
{
   cin >> next;
   product = product * next;
}
```