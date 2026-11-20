Step 2) Now let's look at the code if we were incorporating callbacks. Suppose we wanted to incorporate callbacks based on the value of 1000, 2000 and 3000 milliseconds, the below code shows how we would need to implement these using callbacks.

![](bbox=[0.01, 0.1, 0.99, 0.51])

# Code Explanation:-

+   1. We are calling the Timedelay as a callback with 1000 as the value.
+   2. Next we want to call the Timedelay function again with 2000 as the value.
+   3. Finally, we want to call the Timedelay function again with 3000 as the value.

From the above code, you can see that it becomes messier as we want to start calling the function multiple times.

Step 3) Now let's see how to implement the same code using generators. From the below code you can now see how simple it has become to implement the Timedelay function using generators.