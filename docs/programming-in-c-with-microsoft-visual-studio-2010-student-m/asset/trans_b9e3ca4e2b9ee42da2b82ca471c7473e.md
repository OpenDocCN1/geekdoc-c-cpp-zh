

}
public class MatrixNotCompatibleException
{
}
```

- 4. 修改 MatrixNotCompatibleException 类以继承自 Exception 类。
你的代码应类似于以下代码示例。

```
public class MatrixNotCompatibleException : Exception
{
}
```

- 5. 向 MatrixNotCompatibleException 类添加类型为 Matrix 且名为 firstMatrix 的字段，并将其实例化为 null。
你的代码应类似于以下代码示例。

```
public class MatrixNotCompatibleException : Exception
{
    Matrix firstMatrix = null;
}
```

- 6. 向 MatrixNotCompatibleException 类添加类型为 Matrix 且名为 secondMatrix 的字段，并将其实例化为 null。
你的代码应类似于以下代码示例。

```
public class MatrixNotCompatibleException : Exception
{
    Matrix firstMatrix = null;
    Matrix secondMatrix = null;
}
```

- 7. 向 MatrixNotCompatibleException 类添加类型为 Matrix 且名为 FirstMatrix 的属性，然后添加返回 firstMatrix 字段的 get 访问器。
你的代码应类似于以下代码示例。

```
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

- 8. 向 MatrixNotCompatibleException 类添加类型为 Matrix 且名为 SecondMatrix 的属性，然后添加返回 secondMatrix 字段的 get 访问器。
你的代码应类似于以下代码示例。

```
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

- 9. 向 MatrixNotCompatibleException 类添加以下构造函数。你可以手动输入此代码，也可以使用 Mod10MatrixNotCompatibleExceptionClassConstructors 代码片段。

```
public MatrixNotCompatibleException()
    : base()
{
}

public MatrixNotCompatibleException(string message)
    : base(message)
{
}
```

```
public MatrixNotCompatibleException(string message,
    Exception innerException)
    : base(message, innerException)
{
}
```

```
public MatrixNotCompatibleException(SerializationInfo info,
    StreamingContext context)
    : base(info, context)
{
}
```

- 若要使用代码片段，请键入 Mod10MatrixNotCompatibleExceptionClassConstructors，然后按 TAB 键。

- 10. 向 MatrixNotCompatibleException 类添加一个构造函数。该构造函数应接受两个 Matrix 对象和一个 string 对象作为参数。构造函数应使用 string 对象调用基构造函数，并使用 Matrix 参数实例化 matrix1 和 matrix2 字段。你的代码应类似于以下代码示例。

```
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

在练习结束时，你的代码应类似于以下代码示例。

```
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
```

## 练习 2：为 Matrix 类型实现运算符

### 任务 1：打开入门项目

注意：仅在你无法完成练习 1 时才执行此任务。如果你已成功定义 Matrix 和 MatrixNotCompatibleException 类型，请直接转到任务 2：向 Matrix 类添加加法运算符。

- 打开 E:\Labs\Lab 10\Lab C\Ex2\Starter 文件夹中的 Module10 解决方案：

- a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。

- b. 在“打开项目”对话框中，在“文件名”框中，移动到 E:\Labs\Lab 10\Lab C\Ex2\Starter 文件夹，单击 Module10.sln，然后单击“打开”。

### 任务 2：向 Matrix 类添加加法运算符

- 1. 查看任务列表：

- a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。

- b. 如果“任务列表”显示“用户任务”，在下拉列表框中单击“注释”。

- 2. 打开 Matrix.cs 文件：

- 在“解决方案资源管理器”中，双击 Matrix.cs。

- 3. 将注释“TODO 向 Matrix 类添加加法运算符”替换为 + 运算符的重载，该重载接受两个 Matrix 对象作为参数并返回 Matrix 类的实例。你的代码应类似于以下代码示例。

```
public static Matrix operator +(Matrix matrix1, Matrix matrix2)
{
}
```

- 4. 向 + 运算符添加代码，以检查每个矩阵的大小是否相同（Matrix 类仅支持方阵，因此只需检查矩阵的一个维度）。如果大小不同，请抛出一个新的 MatrixNotCompatibleException 异常，使用矩阵和消息 "Matrices not the same size" 作为参数。

你的代码应类似于以下代码示例。

```
public static Matrix operator +(Matrix matrix1, Matrix matrix2)
{
    if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
    {
    }
    else
    {
        throw new MatrixNotCompatibleException
        (matrix1, matrix2, "Matrices not the same size");
    }
}
```

- 5. 如果两个矩阵大小相同，请添加代码，创建名为 newMatrix 的 Matrix 类新实例，并将其初始化为与任一源矩阵大小相同的矩阵。

你的代码应类似于以下代码示例。

```
public static Matrix operator +(Matrix matrix1, Matrix matrix2)
{
    if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
    {
        Matrix newMatrix = new Matrix(matrix1.data.GetLength(0));
    }
    else
    {
        throw new MatrixNotCompatibleException
        (matrix1, matrix2, "Matrices not the same size");
    }
}
```

- 6. 添加代码以遍历第一个矩阵中的每个项。对于第一个矩阵中的每个项，计算该项与第二个矩阵中对应项的和，并将结果存储在 newMatrix 矩阵的相应位置。

提示：使用 for 循环遍历第一个矩阵中的行，并使用嵌套 for 循环遍历每行中的列。

你的代码应类似于以下代码示例。

