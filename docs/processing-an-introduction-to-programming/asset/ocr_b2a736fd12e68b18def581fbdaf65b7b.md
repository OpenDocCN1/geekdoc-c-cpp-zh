```
for (int count = 0; count <= 6; count = count + 1)
{
   println("temperatures[" + count + "] = " + temperatures[count]);
}
```

We have now created a for loop that will count from 0 up to 6, whereas the indexes of our array run only from 0 to 5. Thus, when we run our program, Processing does display the six elements of the temperatures array in the console:

```
temperatures[0] = 57
temperatures[1] = 10
temperatures[2] = 32
temperatures[3] = 78
temperatures[4] = 212
temperatures[5] = 101
```

However, Processing then displays an error message:

# ArrayIndexOutOfBoundsException: 6

This error message alerts us that an array index has gone out of bounds when Processing tried to use an array index of 6. We can visualize this as

![](bbox=[0.13, 0.5, 0.87, 0.58])

In other words, when the loop counter variable reached 6, Processing tried to output to the console the value of temperatures[6]. However, there is no seventh element in the array with an index of 6, so Processing stopped the program and displayed the above error message. Because the temperatures array can hold six elements, we say that the length of this array is 6. However, it is important to remember that although the length of the array is 6, the last item in this array is not temperatures[6], but rather temperatures[5]. This is because the index of the first element in an array is always zero. The index of the last item in an array is always one less than the length of that array. Save the ProcessArray program. We will continue working with it in the next section.

# The length Property of an Array

Return to the ProcessArray program. A good way to avoid the problem of an array index going out of bounds is by remembering that the index of an array must always