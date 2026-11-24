

6. 在构造函数之后，添加以下代码以向类添加索引器。您可以手动键入此代码，也可以使用 Mod10MatrixClassIndexer 代码片段。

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

索引器接受两个参数，一个指示行，另一个指示列。索引器检查这些值是否在当前矩阵的范围内（即它们不大于矩阵），然后从数据数组中返回索引项的值。

- 要使用代码片段，请键入 Mod10MatrixClassIndexer，然后按 TAB 键。

7. 在索引器之后，添加以下代码以重写 Matrix 类的 ToString 方法。您可以手动键入此代码，也可以使用 Mod10MatrixClassToStringMethod 代码片段。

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

- 要使用代码片段，请键入 Mod10MatrixClassToStringMethod，然后按 TAB 键。

- 8. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 3：创建 MatrixNotCompatibleException 异常类

- 1. 审阅任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果“任务列表”正在显示“用户任务”，在下拉列表框中单击“注释”。

- 2. 如果尚未打开，请打开 Matrix.cs 文件：
  - 在“解决方案资源管理器”中，双击 Matrix.cs。

- 3. 删除注释 TODO: Add the MatrixNotCompatibleException exception class，并向 MatrixOperators 命名空间添加一个公共 MatrixNotCompatibleException 类。

您的代码应类似于以下代码示例。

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

- 4. 修改 MatrixNotCompatibleException 类以继承自 Exception 类。
您的代码应类似于以下代码示例。

```csharp
public class MatrixNotCompatibleException : Exception
{
}
```

- 5. 向 MatrixNotCompatibleException 类添加类型为 Matrix 的 firstMatrix 字段，并将其实例化为 null。
您的代码应类似于以下代码示例。

```csharp
public class MatrixNotCompatibleException : Exception
{
    Matrix firstMatrix = null;
}
```

- 6. 向 MatrixNotCompatibleException 类添加类型为 Matrix 的 secondMatrix 字段，并将其实例化为 null。
您的代码应类似于以下代码示例。

```csharp
public class MatrixNotCompatibleException : Exception
{
    Matrix firstMatrix = null;
    Matrix secondMatrix = null;
}
```

- 7. 向 MatrixNotCompatibleException 类添加类型为 Matrix 的 FirstMatrix 属性，然后添加一个返回 firstMatrix 字段的 get 访问器。
您的代码应类似于以下代码示例。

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

- 8. 向 MatrixNotCompatibleException 类添加类型为 Matrix 的 SecondMatrix 属性，然后添加一个返回 secondMatrix 字段的 get 访问器。您的代码应类似于以下代码示例。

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

- 9. 向 MatrixNotCompatibleException 类添加以下构造函数。您可以手动键入此代码，也可以使用 Mod10MatrixNotCompatibleExceptionClassConstructors 代码片段。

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

- 要使用代码片段，请键入 Mod10MatrixNotCompatibleExceptionClassConstructors，然后按 TAB 键。

- 10. 向 MatrixNotCompatibleException 类添加一个构造函数。该构造函数应接受两个 Matrix 对象和一个字符串对象作为参数。构造函数应使用字符串对象调用基构造函数，并使用 Matrix 参数实例化 matrix1 和 matrix2 字段。您的代码应类似于以下代码示例。

```csharp
public MatrixNotCompatibleException(Matrix matrix1,
    Matrix matrix2, string message)
    : base(message)
{
    firstMatrix = matrix1;
    secondMatrix = matrix2;
}
```

- 11. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

在练习结束时，您的代码应类似于以下代码示例。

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

