The following statement in line 32 defines the variable grossPay and initializes it with the value of hours[index] times payRate:

```
double grossPay = hours[index] * payRate;
```

Array elements may also be used in relational expressions. For example, the following if statement tests cost[20] to determine whether it is less than cost[0]:

```
if (cost[20] < cost[0])
```

And the following statement sets up a while loop to iterate as long as value[place] does not equal 0:

```
while (value[place] != 0)
```

# Thou Shalt Not Assign

The following code defines two integer arrays: newValues and oldValues. newValues is uninitialized and oldValues is initialized with 10, 100, 200, and 300:

```
const int SIZE = 4;
int oldValues[SIZE] = {10, 100, 200, 300};
int newValues[SIZE];
```

At first glance, it might appear that the following statement assigns the contents of the oldValues Arrays to newValues:

```
newValues = oldValues;    // Wrong!
```

Unfortunately, this statement will not work. The only way to assign one array to another is to assign the individual elements in the arrays. Usually, this is best done with a loop, such as:

```
for (int count = 0; count < SIZE; count++)
    newValues[count] = oldValues[count];
```

The reason the assignment operator will not work with an entire array at once is complex, but important to understand. Anytime the name of an array is used without brackets and a subscript, it is seen as the array's beginning memory address. To illustrate this, consider the definition of the arrays newValues and oldValues above. Figure 7-13 depicts the two arrays in memory.

# Figure 7-13

![](bbox=[0.25, 0.75, 0.75, 0.92])