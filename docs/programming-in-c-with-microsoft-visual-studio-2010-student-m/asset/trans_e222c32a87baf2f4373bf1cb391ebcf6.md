

```csharp
public static Matrix operator +(Matrix matrix1, Matrix matrix2)
{
    if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
    {
        Matrix newMatrix = new Matrix(matrix1.data.GetLength(0));
        // Iterate over every row in the matrix.
        for (int x = 0; x < matrix1.data.GetLength(0); x++)
        {
            // Iterate over every column in the matrix.
            for (int y = 0; y < matrix1.data.GetLength(1); y++)
            {
                newMatrix.data[x, y] =
                    matrix1.data[x, y] + matrix2.data[x, y];
            }
        }
    }
    else
    {
        throw new MatrixNotCompatibleException
            (matrix1, matrix2, "Matrices not the same size");
    }
}
```

- 在计算 newMatrix 对象值的代码之后，添加一条语句，将 newMatrix 对象作为 + 运算符的结果返回。你的代码应类似于以下代码示例。

```csharp
public static Matrix operator +(Matrix matrix1, Matrix matrix2)
{
    if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
    {
        Matrix newMatrix = new Matrix(matrix1.data.GetLength(0));
        // Iterate over every row in the matrix.
        for (int x = 0; x < matrix1.data.GetLength(0); x++)
        {
            // Iterate over every column in the matrix.
            for (int y = 0; y < matrix1.data.GetLength(1); y++)
            {
                newMatrix.data[x, y] =
                    matrix1.data[x, y] + matrix2.data[x, y];
            }
        }
        return newMatrix;
    }
    else
    {
        throw new MatrixNotCompatibleException
            (matrix1, matrix2, "Matrices not the same size");
    }
}
```

- 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 3：向 Matrix 类添加减法运算符

- 查看任务列表：
  - 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - 如果“任务列表”显示用户任务，在下拉列表框中单击“注释”。

- 如果 Matrix.cs 文件尚未打开，请打开它：
  - 在“解决方案资源管理器”中，双击 Matrix.cs。

- 将注释“TODO Add a subtraction operator to the Matrix class”替换为 - 运算符的重载，该重载接受两个 Matrix 对象作为参数并返回 Matrix 类的实例。

你的代码应类似于以下代码示例。

```csharp
public static Matrix operator -(Matrix matrix1, Matrix matrix2)
{
}
```

- 向 - 运算符添加代码，以检查每个矩阵的大小是否相同（Matrix 类仅支持方阵，因此只需检查矩阵的一个维度）。如果它们的大小不相同，请使用矩阵和消息“Matrices not the same size”作为参数引发新的 MatrixNotCompatibleException 异常。

你的代码应类似于以下代码示例。

```csharp
public static Matrix operator -(Matrix matrix1, Matrix matrix2)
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

- 如果两个矩阵大小相同，请添加代码，创建名为 newMatrix 的 Matrix 类新实例，并将其初始化为与任一源矩阵大小相同的矩阵。

你的代码应类似于以下代码示例。

```csharp
public static Matrix operator -(Matrix matrix1, Matrix matrix2)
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

- 添加代码以遍历第一个矩阵中的每个项。对于第一个矩阵中的每个项，计算该项与第二个矩阵中对应项的差值，并将结果存储在 newMatrix 矩阵的相应位置中。

你的代码应类似于以下代码示例。

```csharp
public static Matrix operator -(Matrix matrix1, Matrix matrix2)
{
    if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
    {
        Matrix newMatrix = new Matrix(matrix1.data.GetLength(0));
        // Iterate over every row in the matrix.
        for (int x = 0; x < matrix1.data.GetLength(0); x++)
        {
            // Iterate over every column in the matrix.
            for (int y = 0; y < matrix1.data.GetLength(1); y++)
            {
                newMatrix.data[x, y] =
                    matrix1.data[x, y] - matrix2.data[x, y];
            }
        }
    }
    else
    {
        throw new MatrixNotCompatibleException
            (matrix1, matrix2, "Matrices not the same size");
    }
}
```

- 在计算 **newMatrix** 对象值的代码之后，添加一条语句，将 **newMatrix** 对象作为 - 运算符的结果返回。你的代码应类似于以下代码示例。

```csharp
public static Matrix operator -(Matrix matrix1, Matrix matrix2)
{
    if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
    {
        Matrix newMatrix = new Matrix(matrix1.data.GetLength(0));
        // Iterate over every row in the matrix.
        for (int x = 0; x < matrix1.data.GetLength(0); x++)
        {
            // Iterate over every column in the matrix.
            for (int y = 0; y < matrix1.data.GetLength(1); y++)
            {
                newMatrix.data[x, y] =
                    matrix1.data[x, y] - matrix2.data[x, y];
            }
        }

        return newMatrix;
    }
    else
    {
        throw new MatrixNotCompatibleException
            (matrix1, matrix2, "Matrices not the same size");
    }
}
```

- 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 任务 4：向 Matrix 类添加乘法运算符

- 查看任务列表：
  - 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - 如果“任务列表”显示用户任务，在下拉列表框中单击“注释”。

- 如果 Matrix.cs 文件尚未打开，请打开它：
  - 在“解决方案资源管理器”中，双击 Matrix.cs。

- 将注释“TODO Add a multiplication operator to the Matrix class”替换为 * 运算符的重载，该重载接受两个 Matrix 对象作为参数并返回 Matrix 类的实例。你的代码应类似于以下代码示例。

```csharp
public static Matrix operator *(Matrix matrix1, Matrix matrix2)
{
}
```

- 向 * 运算符添加代码，以检查每个矩阵的大小是否相同（Matrix 类仅支持方阵，因此只需检查矩阵的一个维度）。如果它们的大小不相同，请使用矩阵和消息“Matrices not the same size”作为参数引发新的 MatrixNotCompatibleException 异常。你的代码应类似于以下代码示例。

```csharp
public static Matrix operator *(Matrix matrix1, Matrix matrix2)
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

- 向条件块添加代码，创建名为 newMatrix 的 Matrix 类新实例，并将其初始化为与源矩阵大小相同的矩阵。你的代码应类似于以下代码示例。

```csharp
public static Matrix operator *(Matrix matrix1, Matrix matrix2)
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

- 添加代码以遍历第一个矩阵中的每个项并计算两个矩阵的乘积，将结果存储在 newMatrix 矩阵中。请记住，要计算 newMatrix 中的每个元素 x<sub>ij</sub>，必须计算第一个矩阵中行 a 的每个值与第二个矩阵中列 b 的每个值的乘积之和。

你的代码应类似于以下代码示例。

```csharp
public static Matrix operator *(Matrix matrix1, Matrix matrix2)
{
    if (matrix1.data.GetLength(0) == matrix2.data.GetLength(0))
    {
        Matrix newMatrix = new Matrix(matrix1.data.GetLength(0));
        // Iterate over every row in the matrix.
        for (int x = 0; x < matrix1.data.GetLength(0); x++)
        {
            // Iterate over every column in the matrix.
            for (int y = 0; y < matrix1.data.GetLength(1); y++)
            {
                int temp = 0;
                for (int z = 0; z < matrix1.data.GetLength(0); z++)
                    temp += matrix1.data[x, z] * matrix2.data[z, y];
                newMatrix.data[x, y] = temp;
            }
        }
    }
    else
    {
        throw new MatrixNotCompatibleException
            (matrix1, matrix2, "Matrices not the same size");
    }
}
```

- 在计算 newMatrix 对象值的代码之后，添加一条语句，将 newMatrix 对象作为 * 运算符的结果返回。

你的代码应类似于以下代码示例。

