Let's trace the execution of the following statement:

```
System.out.println(largest(list, 0, 3));
```

Here, upperIndex = 3 and the list has four elements. Figure 13-4 traces the execution of largest(list, 0, 3).

![](bbox=[0.178, 0.22, 0.905, 0.62])

FIGURE 13-4 Execution of largest(list, 0, 3)

The value returned by the expression largest(list, 0, 3) is 12, which is the largest element in list.

The following Java program uses the method largest to determine the largest element in the list:

```
//Recursion: Largest Element in an Array
import java.io.*;
public class LargestElementInAnArray
{
   public static void main(String[] args)
   {
      int[] intArray = {23, 43, 35, 38, 67, 12, 76,
                        10, 34, 8};
```