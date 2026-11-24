```
namespace MatrixOperators
{
    public class Matrix
    {
        // TODO Add an addition operator to the Matrix class.
        // TODO Add a subtraction operator to the Matrix class.
        // TODO Add a multiplication operator to the Matrix class.
    }
    // TODO: Add the MatrixNotCompatibleException exception class.
}
```

4. Add a two-dimensional array of integers named data to the Matrix class.
Your code should resemble the following code example.

```
public class Matrix
{
    int[,] data;
    // TODO Add an addition operator to the Matrix class.
    // TODO Add a subtraction operator to the Matrix class.
    // TODO Add a multiplication operator to the Matrix class.
}
```

5. Add a public constructor to the Matrix class. The constructor should take a
single integer parameter called size and initialize the data array to a square
array by using the value passed to the constructor as the size of each
dimension of the array.
Your code should resemble the following code example.

```
public class Matrix
{
    int[,] data;
    public Matrix(int size)
    {
        data = new int[size, size];
        ...
    }
}
```