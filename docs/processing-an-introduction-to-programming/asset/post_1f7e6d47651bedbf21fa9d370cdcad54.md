
```
println("temperatures[" + count + "] = " + temperatures[count]);
}
println("array length: " + temperatures.length);
```

This brings the number of array elements up to seven. The index of the last element is 6. We can visualize this as

| | temperatures |
|---|---|
| 0 | 57 |
| 1 | 10 |
| 2 | 32 |
| 3 | 78 |
| 4 | 212 |
| 5 | 101 |
| 6 | 15 |

By using the array's length property, when we run this program, all seven elements are displayed to the console, along with the array's new length:

```
temperatures[0] = 57
temperatures[1] = 10
temperatures[2] = 32
temperatures[3] = 78
temperatures[4] = 212
temperatures[5] = 101
temperatures[6] = 15
array length: 7
```

Likewise, suppose that we shorten the list to only five initial elements:

```
int[] temperatures = {57, 10, 32, 78, 212};
for (int count = 0; count < temperatures.length; count = count + 1)
{
println("temperatures[" + count + "] = " + temperatures[count]);
}
println("array length: " + temperatures.length);
```

The length of the array is now 5. The index of the last element in the array is 4. We can visualize this as

| | temperatures |
|---|---|
| 0 | 57 |
| 1 | 10 |
| 2 | 32 |
| 3 | 78 |
| 4 | 212 |

By using the array's length property, when we run the preceding program, all five elements of the array are displayed in the console, along with the array's new list, without an error message resulting:

```
temperatures[0] = 57
temperatures[1] = 10
temperatures[2] = 32
temperatures[3] = 78
temperatures[4] = 212
array length: 5
```

Finally, suppose we return to our original list of six elements:

```
int[] temperatures = {57, 10, 32, 78, 212, 101};

for (int count = 0; count < 6; count = count + 1)
{
    println("temperatures[" + count + "] = " + temperatures[count]);
}

println("array length: " + temperatures.length);
```

The length of the array is once again 6. The index of the last element in the array is once again 5. We can visualize this as

| | temperatures |
|---|---|
| 0 | 57 |
| 1 | 10 |
| 2 | 32 |
| 3 | 78 |
| 4 | 212 |
| 5 | 101 |

Thus, when we run our program, we once again see the proper output of the array elements and array length:

```
temperatures[0] = 57
temperatures[1] = 10
temperatures[2] = 32
temperatures[3] = 78
temperatures[4] = 212
temperatures[5] = 101
array length: 6
```

As we can see, by using the length property of the array in the condition of our for statement, we do not need to make any modifications to the for statement if we change the number of initial elements of our array. Using the length property in this way also makes our code more readable. When we write our for statement's test condition as

```
count < temperatures.length
```

we make it clearer to a reader of our code that we wish to stop the value of the loop counter variable from going beyond the end of the array. If we had used a specific value,

```
count < 6
```

then our intention would be less clear.

Save the ProcessArray program. We will continue working with it in the next section.

## Processing an Array: Calculating the Average Temperature

Let's look at another example of processing an array: calculating an average of the elements of the array. Return to the ProcessArray program. Select File > Save As and resave the ProcessArray program as AverageTemp.

![](img/d1536b76dc9068b304a24b0563beff53_504_0.png)

We can visualize our current array as

| | temperatures |
|---|---|
| 0 | 57 |
| 1 | 10 |
| 2 | 32 |
| 3 | 78 |
| 4 | 212 |
| 5 | 101 |

And our current program is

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

![](img/d1536b76dc9068b304a24b0563beff53_505_0.png)

We can easily keep a running total of the elements as we step through the array by inserting the following statement into our For loop:

```
for (int count = 0; count < temperatures.length; count = count + 1)
{
    println("temperatures[" + count + "] = " + temperatures[count]);
    sum = sum + temperatures[count];
}
```

Let's take a closer look at how this assignment statement will operate. As always, any expression on the right-hand side of the assignment operator (=) will be evaluated first. As before, you may add parentheses to enclose the right-hand side if it makes this assignment statement easier for you to understand:

```
sum = (sum + temperatures[count]);
```

At this point, the values of the sum and count variables are both zero. We can visualize this as

![](img/d1536b76dc9068b304a24b0563beff53_506_0.png)

To evaluate this expression on the right-hand side, the current value of the sum variable must be retrieved. During this first pass through the for loop, the initial value retrieved from the sum variable is 0. We can visualize this as

![](img/d1536b76dc9068b304a24b0563beff53_506_1.png)

The value of the count variable during the first pass through the for loop is also 0. Thus, our expression essentially becomes

![](img/d1536b76dc9068b304a24b0563beff53_506_2.png)

The value retrieved from temperatures[0] is 57. We can visualize this as

![](img/d1536b76dc9068b304a24b0563beff53_506_3.png)

| | temperatures |
|---|---|
| 0 | 57 |
| 1 | 10 |
| 2 | 32 |
| 3 | 78 |
| 4 | 212 |
| 5 | 101 |

Thus, the addition operation essentially becomes

![](img/d1536b76dc9068b304a24b0563beff53_506_4.png)

The addition operation is now performed, completing the evaluation of the right-hand side. Thus, the assignment statement becomes

```
sum = 57;
```

Thus, we can visualize this assignment operation and its result as

![](img/d1536b76dc9068b304a24b0563beff53_507_0.png)

During the second pass through the for loop, this assignment statement is performed again:

```
for (int count = 0; count < temperatures.length; count = count + 1)
{
    println("temperatures[" + count + "] = " + temperatures[count]);
    sum = sum + temperatures[count];
}
```

Once again, the expression on the right-hand side of the assignment operator (=) will be evaluated first. The value of our sum variable is currently 57, and the value of the count variable is currently 1. We can visualize this as

![](img/d1536b76dc9068b304a24b0563beff53_507_1.png)

To evaluate this expression on the right-hand side, the current value of the sum variable must be retrieved. We can visualize this as

![](img/d1536b76dc9068b304a24b0563beff53_507_2.png)

A copy of the current value of the count variable is also retrieved. We can visualize this as

![](img/d1536b76dc9068b304a24b0563beff53_507_3.png)

The value retrieved from temperatures[1] is 10. We can visualize this as

```
sum = 57 + 10;
```

| temperatures |
|---|
| 57 |
| 10 |
| 32 |
| 78 |
| 212 |
| 101 |

Thus, the addition operation in the expression essentially becomes

```
sum = 57 + 10;
```

The addition operation can now be performed, completing the evaluation of the right-hand side. Thus, the assignment statement becomes

```
sum = 67;
```

Thus, 67 is stored as the new value of the sum variable. We can visualize this assignment operation and its result as

![](img/d1536b76dc9068b304a24b0563beff53_508_0.png)

This assignment statement is performed four more times, once during each of the remaining four passes through the for loop:

```
for (int count = 0; count < temperatures.length; count = count + 1)
{
    println("temperatures[" + count + "] = " + temperatures[count]);
    sum = sum + temperatures[count];
}
```

The final result is that the total of all six elements of the array is stored in the sum variable. We can visualize this as

![](img/d1536b76dc9068b304a24b0563beff53_508_1.png)

Let's add a statement after the for loop to display the resulting value of the sum variable, so we can check the sum that has been calculated:
