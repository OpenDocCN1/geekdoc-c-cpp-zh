As you can see in Figure 6-17, the program displays the four original values, then passes each to the MethodGetsOneInt() method, where it is displayed and then changed to 999. After the method executes four times, the Main() method displays the four values again, showing that they are unchanged by the assignments within MethodGetsOneInt(). The oneVal variable is local to the MethodGetsOneInt() method; therefore, any changes to variables passed into the method are not permanent and are not reflected in the array declared in the Main() program. Each oneVal variable in the MethodGetsOneInt() method holds only a copy of the array element passed into the method, and the oneVal variable holding the assigned value of 999 exists only while the MethodGetsOneInt() method is executing.

Instead of passing a single array element to a method, you can pass an entire array as a parameter. You indicate that a method parameter must be an array by placing square brackets after the data type in the method's parameter list. When you pass an array to a method, changes you make to array elements within the method are permanent; that is, they are reflected in the original array that was sent to the method. Arrays, like all objects but unlike built-in types, are passed by reference; that is, the method receives the actual memory address of the array and has access to the actual values in the array elements.

> TIP
> You can create and pass an unnamed array to a method in a single step. For example, you can write the following:
> MethodThatAcceptsArray(new int[] { 45, 67, 89 });

The program shown in Figure 6-18 creates an array of four integers. After the integers are printed, the entire array is passed to a method named MethodGetsArray() in the shaded statement. Within the method header, the parameter is declared as an array by using square brackets after the parameter type. Within the method, the numbers are printed, which shows that they retain their values from Main() upon entering the method, but then the value 888 is assigned to each number. Even though MethodGetsArray() is a void method (meaning that nothing is returned to the Main() method), when the program prints the array for the second time within the Main() method, all of the values have been changed to 888, as you can see in Figure 6-19. Because arrays are passed by reference, the MethodGetsArray() method "knows" the address of the array declared in Main() and makes its changes directly to the original array that was declared in the Main() method.

You can pass a multidimensional array to a method by indicating the appropriate number of dimensions after the data type in the method header. For example, the following method headers accept two-dimensional arrays of ints and doubles, respectively:

```
public static void displayScores(int[] scoresArray)
public static boolean areAllPricesHigh(double[] prices)
```

With jagged arrays, you can insert the appropriate number of square brackets after the data type in the method header. For example, the following method headers accept jagged arrays of ints and doubles, respectively:

```
public static void displayIDs(int[][] idArray)
public static double computeTotal(double[][] prices)
```

> OTS
> You probably have seen that methods can alter arrays after they are passed to them. When you use the Sort() and BinarySearch() methods, the methods change the array contents.

> HOT
> Recall that in Chapter 5 you learned how two-dimensional arrays are stored in computer memory