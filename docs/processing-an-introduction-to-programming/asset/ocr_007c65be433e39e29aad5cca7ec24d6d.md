And we can visualize the resulting array as

| temperatures |
| --- |
| 0 | 0 |
| 1 | 0 |
| 2 | 0 |
| 3 | 0 |
| 4 | 0 |
| 5 | 0 |

We can verify the contents of this array by running our program and examining the resulting output:

```
[0] 0
[1] 0
[2] 0
[3] 0
[4] 0
[5] 0
```

Why did Processing initialize each element of the array to zero? Whenever we create a new array but do not specify initial values for it, Processing initializes the array with default values. As we've seen in our current example, 0 is the default value for an element in an array of type int. On the other hand, 0.0 is the default value for an element in an array of type float. To illustrate, let's change the type of our temperatures array to float:

```
float[] temperatures = new float[6];
printArray(temperatures);
```

Now, this first statement in our program causes Processing to do the following:

+   1) Processing sets aside locations in the computer's memory for a new array of six float values.
+   
+   2) Processing stores in the temperatures variable the address in the computer's memory where this new array is located.
+   
+   3) Processing initializes all the elements in this new array to 0.0, the default value for a float array.

We can visualize this behind-the-scenes process as