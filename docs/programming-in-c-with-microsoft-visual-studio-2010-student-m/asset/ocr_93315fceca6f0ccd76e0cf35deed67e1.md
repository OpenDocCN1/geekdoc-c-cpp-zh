The SolveGaussian method will make a copy of the arrays passed in as parameters to avoid changing the original data that the user provided.

Your code should resemble the following code example.

```
...
private static double[] DeepCopy1D(double[] array)
{
}
...
```

+   3. In the DeepCopy1D method, add code to create a deep copy of the one-dimensional array that was passed into the method. Your code should perform the following tasks:

+   a. Create and initialize an array with the same number of columns as the array that was passed in.

+   b. Copy the values in the array that was passed as a parameter into the new array.

+   c. Return the new array.

Your code should resemble the following code example.

```
...
private static double[] DeepCopy1D(double[] array)
{
    // Get dimensions
    int columns = array.GetLength(0);

    // Initialize a new array
    double[] newArray = new double[columns];

    // Copy the values
    for (int i = 0; i < columns; i++)
    {
        newArray[i] = array[i];
    }

    return newArray;
}
...
```

+   4. In the Gauss class, declare another private static method called DeepCopy2D. The method should accept and return a two-dimensional double array.

Your code should resemble the following code example.