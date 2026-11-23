```
```
temperatures[0] = 57
temperatures[1] = 10
temperatures[2] = 32
temperatures[3] = 78
temperatures[4] = 212
temperatures[5] = 101
array length: 6
```
```

As we can see, by using the length property of the array in the condition of our for statement, we do not need to make any modifications to the for statement if we change the number of initial elements of our array. Using the length property in this way also makes our code more readable. When we write our for statement's test condition as

```
```
count < temperatures.length
```
```

we make it clearer to a reader of our code that we wish to stop the value of the loop counter variable from going beyond the end of the array. If we had used a specific value,

```
```
count < 6
```
```

then our intention would be less clear.

Save the ProcessArray program. We will continue working with it in the next section.

# Processing an Array: Calculating the Average Temperature

Let's look at another example of processing an array: calculating an average of the elements of the array. Return to the ProcessArray program. Select File > Save As and resave the ProcessArray program as AverageTemp.

![](bbox=[0.41, 0.62, 0.58, 0.69])

We can visualize our current array as

| temperatures |
|---|---|
| 0 | 57 |
| 1 | 10 |
| 2 | 32 |
| 3 | 78 |
| 4 | 212 |
| 5 | 101 |

And our current program is