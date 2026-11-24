```
```csharp
}
public class MatrixNotCompatibleException : Exception
{
    Matrix firstMatrix = null;
    Matrix secondMatrix = null;
    public Matrix FirstMatrix
    {
        get
        {
            return firstMaxtrix;
        }
    }
    public Matrix SecondMatrix
    {
        get
        {
            return secondMaxtrix;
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
```
```