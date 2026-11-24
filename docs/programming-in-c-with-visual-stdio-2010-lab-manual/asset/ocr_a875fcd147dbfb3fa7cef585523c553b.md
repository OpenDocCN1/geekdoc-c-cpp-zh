+   3. Open the Module10 solution in the E:\Labfiles\Lab 10\Lab C\Ex1\Starter folder.

# Task 2: Create a Matrix class

+   1. In Visual Studio, review the task list.

+   2. Open the Matrix.cs file.

+   3. Remove the comment TODO: Add the Matrix class and add a public Matrix class to the MatrixOperators namespace.

+   4. Add a two-dimensional array of integers named data to the Matrix class.

+   5. Add a public constructor to the Matrix class. The constructor should take a single integer parameter called size and initialize the data array to a square array by using the value passed to the constructor as the size of each dimension of the array.

+   6. After the constructor, add the following code to add an indexer to the class. You can either type this code manually, or you can use the Mod10MatrixClassIndexer code snippet.

```
public int this[int RowIndex, int ColumnIndex]
{
    get
    {
        if (RowIndex > data.GetUpperBound(0) ||
            ColumnIndex > data.GetUpperBound(0))
        {
            throw new IndexOutOfRangeException();
        }
    else
    {
        return data[RowIndex, ColumnIndex];
    }
}

    set
    {
        if (RowIndex > data.GetUpperBound(0) ||
            ColumnIndex > data.GetUpperBound(0))
        {
            throw new IndexOutOfRangeException();
}
```