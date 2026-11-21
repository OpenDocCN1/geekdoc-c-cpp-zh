+   2. Delete the four `WriteLine()` statements that print the four array values and replace them with the following `for` loop:

```
for(int x = 0; x < 4; ++x)
 Console.WriteLine("Pay rate {0} is {1}",
 x, payRate[x].ToString("C"));
```

In this version of the statement, as x varies from 0 through 3, the value of x and the value of payRate[x] are both displayed.

+   3. Save, compile, and run the program. Again, the output is the same as in Figure 5-19.

# USING THE Length PROPERTY WITH AN ARRAY

Next, you will modify the ArrayDemo3 program to use the Length property. By doing so, no changes will be necessary to the `for` loop if you change the array size later—the Length field will automatically be updated to hold the current size of the array.

# To use the Length property:

+   1. Open the ArrayDemo3.cs file in your text editor and immediately save it as ArrayDemo4.cs. Change the class name to ArrayDemo4.
+   2. Within the `for` statement that prints the array elements, change the 4 to `payRate.Length`.
+   3. Save, compile, and execute the program. The output is the same as in Figure 5-19.
+   4. At the end of the list of pay rates, insert a comma and a new, fifth rate of 22.22.
+   5. Save the program, then compile and execute it again. The output looks like Figure 5-20. Even though you only added a new pay rate without making any other adjustments to the program, all five pay rates print correctly because C# adjusted the Length property.

![](bbox=[0.02, 0.64, 0.37, 0.81])

Figure 5-20 Output of ArrayDemo4 program

# USING THE Sort() AND Reverse() METHODS

In the next steps you will create an array of integers and use the Sort() and Reverse() methods to manipulate it.