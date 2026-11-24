
6. After the constructor, add the following code to add an indexer to the class. You can either type this code manually, or you can use the Mod10MatrixClassIndexer code snippet.

```csharp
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
        else
        {
            data[RowIndex, ColumnIndex] = value;
        }
    }
}
```

The indexer takes two parameters, one that indicates the row, and another that indicates the column. The indexer checks that the values are in range for the current matrix (that they are not bigger than the matrix) and then returns the value of the indexed item from the data array.

- To use the code snippet, type Mod10MatrixClassIndexer and then press the TAB key.

7. After the indexer, add the following code to override the ToString method of the Matrix class. You can either type this code manually, or you can use the Mod10MatrixClassToStringMethod code snippet.

```csharp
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

- To use the code snippet, type Mod10MatrixClassToStringMethod and then press the TAB key.

- 8. Build the solution and correct any errors:
  - On the Build menu, click Build Solution. Correct any errors.

## Task 3: Create a MatrixNotCompatibleException exception class

- 1. Review the task list:
  - a. If the task list is not already visible, on the View menu, click Task List.
  - b. If the Task List is displaying User Tasks, in the drop-down list box click Comments.

- 2. If it is not already open, open the Matrix.cs file:
  - In Solution Explorer, double-click Matrix.cs.

- 3. Remove the comment TODO: Add the MatrixNotCompatibleException exception class and add a public MatrixNotCompatibleException class to the MatrixOperators namespace.

Your code should resemble the following code example.

```csharp
namespace MatrixOperators
{
    public class Matrix
    {
        ...
    }
}
public class MatrixNotCompatibleException
{
}
```

- 4. Modify the MatrixNotCompatibleException class to inherit from the Exception class.
Your code should resemble the following code example.

```csharp
public class MatrixNotCompatibleException : Exception
{
}
```

- 5. Add a field of type Matrix called firstMatrix to the MatrixNotCompatibleException class and instantiate it to null.
Your code should resemble the following code example.

```csharp
public class MatrixNotCompatibleException : Exception
{
    Matrix firstMatrix = null;
}
```

- 6. Add a field of type Matrix called secondMatrix to the MatrixNotCompatibleException class and instantiate it to null.
Your code should resemble the following code example.

```csharp
public class MatrixNotCompatibleException : Exception
{
    Matrix firstMatrix = null;
    Matrix secondMatrix = null;
}
```

- 7. Add a property of type Matrix called FirstMatrix to the MatrixNotCompatibleException class, and then add a get accessor that returns the firstMatrix field.
Your code should resemble the following code example.

```csharp
public class MatrixNotCompatibleException : Exception
{
    Matrix firstMatrix = null;
    Matrix secondMatrix = null;
    public Matrix FirstMatrix
    {
        get
        {
            return firstMatrix;
        }
    }
}
```

- 8. Add a property of type Matrix called SecondMatrix to the MatrixNotCompatibleException class, and then add a get accessor that returns the secondMatrix field. Your code should resemble the following code example.

```csharp
public class MatrixNotCompatibleException : Exception
{
    Matrix firstMatrix = null;
    Matrix secondMatrix = null;

    public Matrix FirstMatrix
    {
        get
        {
            return firstMatrix;
        }
    }

    public Matrix SecondMatrix
    {
        get
        {
            return secondMatrix;
        }
    }
}
```

- 9. Add the following constructors to the MatrixNotCompatibleException class. You can either type this code manually, or you can use the Mod10MatrixNotCompatibleExceptionClassConstructors code snippet.

```csharp
public MatrixNotCompatibleExceptionClassConstructors()
    : base()
{
}

public MatrixNotCompatibleException(string message)
    : base(message)
{
}

public MatrixNotCompatibleException(string message,
    Exception innerException)
    : base(message, innerException)
{
}

public MatrixNotCompatibleException(SerializationInfo info,
    StreamingContext context)
    : base(info, context)
{
}
```

- To use the code snippet, type Mod10MatrixNotCompatibleExceptionClassConstructors and then press the TAB key.

- 10. Add a constructor to the MatrixNotCompatibleException class. The constructor should take two Matrix objects and a string object as parameters. The constructor should use the string object to call the base constructor and instantiate the matrix1 and matrix2 fields by using the Matrix parameters. Your code should resemble the following code example.

```csharp
public MatrixNotCompatibleException(Matrix matrix1,
    Matrix matrix2, string message)
    : base(message)
{
    firstMatrix = matrix1;
    secondMatrix = matrix2;
}
```

- 11. Build the solution and correct any errors:
  - On the Build menu, click Build Solution. Correct any errors.

At the end of the exercise, your code should resemble the following code example.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Runtime.Serialization;

namespace MatrixOperators
{
    public class Matrix
    {
        int[,] data;
        public Matrix(int Size)
        {
            data = new int[Size, Size];
        }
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
                else
                {
                    data[RowIndex, ColumnIndex] = value;
                }
            }
        }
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
    }
}
public class MatrixNotCompatibleException : Exception
{
    Matrix firstMatrix = null;
    Matrix secondMatrix = null;
    public Matrix FirstMatrix
    {
        get
        {
            return firstMatrix;
        }
    }
    public Matrix SecondMatrix
    {
        get
        {
            return secondMatrix;
        }
    }
    public MatrixNotCompatibleException()
        : base()
    {
    }
    public MatrixNotCompatibleException(string message)
        : base(message)
    {
    }
    public MatrixNotCompatibleException(string message,
        Exception innerException)
        : base(message, innerException)
    {
    }
    public MatrixNotCompatibleException(SerializationInfo info,
        StreamingContext context)
        : base(info, context)
    {
    }
    public MatrixNotCompatibleException(Matrix matrix1,
        Matrix matrix2, string message)
        : base(message)
    {
        firstMatrix = matrix1;
        secondMatrix = matrix2;
    }
}
