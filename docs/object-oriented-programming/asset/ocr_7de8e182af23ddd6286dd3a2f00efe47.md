# Listing 22: Using the nested loop Statement

```
class NestedLoopDemo
{
public static void main(String args[])
{
int num1,num2;
for(num1 = 0; num2 < 3; num2++)
{
for(num1 = 0; num1 <= 2; num1++)
{
System.out.println(num2 + " " + num1);
}
}
}
}
```

In Listing 22, executions begin with the outer for loop in which num2 is initialized to 0. Now, the execution enters into the inner for loop where num1 is set to 0. The inner for loop continues to execute until the condition becomes false. In this way, the inner loop is executed three times, with num1 changing its value from 0 to 2.

Once the inner for loop is completed, then the execution goes to the outer for loop and num2 is set to 1. This time, the execution again comes into the inner for loop and the statements following this loop will execute again for three times. Again, the control goes back to the outer for loop and num2 is set to 2. The outer loop executes till its value exceeds 3. In this way, the outer loop executes for 4 times.

In Listing 9, the outer loop for loop is executed 4 times and the inner for loop is executed 3 times for each value of num2 and hence inner loop is executed 12 times in total, as shown in Figure 22:

![](bbox=[0.345, 0.555, 0.725, 0.72])

Figure 22: Showing the Output of the NestedLoopDemo Program

Implementation of nested for loops is shown in Figure 22. Here, a for loop is used within another for loop. The outer for loop is first executed. Variable for controlling the iteration for this loop is num2, which is set to an initial value of 0. The control soon goes to the inner for loop where num1 is set to 0. This loop executes till the value of num1 exceeds 2. In that case, the inner loop executes 3 times. The outer loop executes till the value of num2 set to 0 and that of num1 as 0, 1, and 2 respectively in all the three executions.