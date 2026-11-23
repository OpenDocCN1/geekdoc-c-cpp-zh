```
int[] temperatures = {57, 10, 32, 78, 212, 101};
for (int count = 0; count < temperatures.length; count = count + 1)
{
    println("temperatures[" + count + "] = " + temperatures[count]);
}

println("array length: " + temperatures.length);
```

When we run this program, we see the following output to the console:

```
temperatures[0] = 57
temperatures[1] = 10
temperatures[2] = 32
temperatures[3] = 78
temperatures[4] = 212
temperatures[5] = 101
array length: 6
```

In order to calculate the average temperature, we will first need to calculate the sum of the temperatures in our array. Because the values in the temperatures array are of type int, it seems to make sense to use an int variable to calculate this sum. We also need to initialize this variable to zero. To help keep our code more concise, let's perform this declaration and initialization in a single statement by writing the following:

```
int[] temperatures = {57, 10, 32, 78, 212, 101};
int sum = 0;

for (int count = 0; count < temperatures.length; count = count + 1)
{
    println("temperatures[" + count + "] = " + temperatures[count]);
}

println("array length: " + temperatures.length);
```

We can visualize the effect of this added statement as

![](bbox=[0.4, 0.755, 0.58, 0.815])

We can easily keep a running total of the elements as we step through the array by inserting the following statement into our For loop: