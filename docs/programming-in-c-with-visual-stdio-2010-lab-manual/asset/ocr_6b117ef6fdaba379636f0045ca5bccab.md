```
}
else
{
    data[RowIndex, ColumnIndex] = value;
}
}
}
```

The indexer takes two parameters, one that indicates the row, and another that indicates the column. The indexer checks that the values are in range for the current matrix (that they are not bigger than the matrix) and then returns the value of the indexed item from the data array.

+   7. After the indexer, add the following code to override the **ToString** method of the **Matrix** class. You can either type this code manually, or you can use the Mod10MatrixClassToStringMethod code snippet.

```
public override string ToString()
{
    StringBuilder builder = new StringBuilder();

    // Iterate over every row in the matrix.
    for (int x = 0; x < data.GetLength(0); x++)
    {
        // Iterate over every column in the matrix.
        for (int y = 0; y < data.GetLength(1); y++)
        {
            builder.AppendFormat("{0}\t", data[x, y]);
        }
        builder.Append(Environment.NewLine);
    }

    return builder.ToString();
}
```

+   8. Build the solution and correct any errors.

# Task 3: Create a MatrixNotCompatibleException exception class

+   1. In Visual Studio, review the task list.

+   2. If it is not already open, open the Matrix.cs file.