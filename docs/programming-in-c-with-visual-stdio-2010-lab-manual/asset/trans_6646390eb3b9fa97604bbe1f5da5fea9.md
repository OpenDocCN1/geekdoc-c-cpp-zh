

```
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

## 练习 2：为 Matrix 类型实现运算符

### 场景

在本练习中，你将向 Matrix 类添加加法、减法和乘法运算符。本练习中添加的运算符仅在两个操作数为相同大小的矩阵时才会运行。你将确保操作数大小相同–如果不相同，则会引发 MatrixNotCompatibleException 异常。

本练习的主要任务如下：

- 1. 打开入门项目。
- 2. 向 Matrix 类添加加法运算符。
- 3. 向 Matrix 类添加减法运算符。
- 4. 向 Matrix 类添加乘法运算符。

### 任务 1：打开入门项目

注意：仅在你无法完成练习 1 时才执行此任务。如果你已成功定义 Matrix 和 MatrixNotCompatibleException 类型，请直接跳转到任务 2：向 Matrix 类添加加法运算符。

- 打开 E:\Labfiles\Lab 10\Lab C\Ex2\Starter 文件夹中的 Module10 解决方案。

### 任务 2：向 Matrix 类添加加法运算符

- 1. 在 Visual Studio 中，查看任务列表。
- 2. 打开 Matrix.cs 文件。
- 3. 将注释 "TODO Add an addition operator to the Matrix class" 替换为 + 运算符的重载，该重载接受两个 Matrix 对象作为参数并返回 Matrix 类的实例。
- 4. 向 + 运算符添加代码，以检查每个矩阵的大小是否相同（Matrix 类仅支持方阵，因此你只需检查矩阵的一个维度）。如果大小不同，请使用矩阵和消息 "Matrices not the same size" 作为参数引发新的 MatrixNotCompatibleException 异常。
- 5. 如果两个矩阵大小相同，请添加代码，创建名为 newMatrix 的 Matrix 类新实例，并将其初始化为与任一源矩阵大小相同的矩阵。
- 6. 添加代码以遍历第一个矩阵中的每个项。对于第一个矩阵中的每个项，计算该项与第二个矩阵中对应项的和，并将结果存储在 newMatrix 矩阵的对应位置。

提示：使用 for 循环遍历第一个矩阵中的行，并使用嵌套 for 循环遍历每行中的列。

- 7. 在计算 newMatrix 对象值的代码之后，添加一条语句，将 newMatrix 对象作为 + 运算符的结果返回。
- 8. 生成解决方案并纠正任何错误。

### 任务 3：向 Matrix 类添加减法运算符

- 1. 在 Visual Studio 中，查看任务列表。
- 2. 如果 Matrix.cs 文件尚未打开，请打开它。
- 3. 将注释 "TODO Add a subtraction operator to the Matrix class" 替换为 - 运算符的重载，该重载接受两个 Matrix 对象作为参数并返回 Matrix 类的实例。
- 4. 向 - 运算符添加代码，以检查每个矩阵的大小是否相同（Matrix 类仅支持方阵，因此你只需检查矩阵的一个维度）。如果大小不同，请使用矩阵和消息 "Matrices not the same size" 作为参数引发新的 MatrixNotCompatibleException 异常。
- 5. 如果两个矩阵大小相同，请添加代码，创建名为 newMatrix 的 Matrix 类新实例，并将其初始化为与任一源矩阵大小相同的矩阵。
- 6. 添加代码以遍历第一个矩阵中的每个项。对于第一个矩阵中的每个项，计算该项与第二个矩阵中对应项的差，并将结果存储在 newMatrix 矩阵的对应位置。
- 7. 在计算 newMatrix 对象值的代码之后，添加一条语句，将 newMatrix 对象作为 - 运算符的结果返回。
- 8. 生成解决方案并纠正任何错误。

### 任务 4：向 Matrix 类添加乘法运算符

- 1. 在 Visual Studio 中，查看任务列表。
- 2. 如果 Matrix.cs 文件尚未打开，请打开它。
- 3. 将注释 "TODO Add a multiplication operator to the Matrix class" 替换为 * 运算符的重载，该重载接受两个 Matrix 对象作为参数并返回 Matrix 类的实例。
- 4. 向 * 运算符添加代码，以检查每个矩阵的大小是否相同（Matrix 类仅支持方阵，因此你只需检查矩阵的一个维度）。如果大小不同，请使用矩阵和消息 "Matrices not the same size" 作为参数引发新的 MatrixNotCompatibleException 异常。
- 5. 向条件块添加代码，创建名为 newMatrix 的 Matrix 类新实例，并将其初始化为与源矩阵大小相同的矩阵。
- 6. 添加代码以遍历第一个矩阵中的每个项并计算两个矩阵的乘积，将结果存储在 newMatrix 矩阵中。请记住，要计算 newMatrix 中的每个元素 x<sub>i,j</sub>，你必须计算第一个矩阵中第 i 行的每个值与第二个矩阵中第 j 列的每个值的乘积之和。
- 7. 在计算 newMatrix 对象值的代码之后，添加一条语句，将 newMatrix 对象作为 * 运算符的结果返回。
- 8. 生成解决方案并纠正任何错误。

## 练习 3：测试 Matrix 类型的运算符

### 场景

在本练习中，你将使用测试 harness 来测试在上一个练习中开发的 Matrix 类中的运算符。

本练习的主要任务如下：

- 1. 将测试 harness 添加到解决方案中。
- 2. 添加代码以测试 Matrix 类中的运算符。
- 3. 使用测试 harness 测试矩阵运算符。

### 任务 1：将测试 harness 添加到解决方案中

本实验的测试 harness 应用程序是一个简单的控制台应用程序，旨在测试 Matrix 类的功能。它不包含任何异常处理，以确保不会隐藏你开发的类引发的任何异常。

- 1. 将测试 harness 添加到解决方案中。测试 harness 是一个名为 Exercise3TestHarness 的项目，位于 E:\Labfiles\Lab 10\Lab C\Ex3\Starter\Exercise3TestHarness 文件夹中。
- 2. 将 Exercise3TestHarness 项目设置为解决方案的启动项目。

### 任务 2：添加代码以测试 Matrix 类中的运算符

- 1. 在 Visual Studio 中，查看任务列表。
- 2. 打开 Program.cs 文件。
- 3. 查看 Main 方法。
  该方法创建两个名为 matrix1 和 matrix2 的 3x3 方阵，并用示例数据填充它们。然后，该方法使用 ToString 方法将它们的内容显示到控制台。
- 4. 删除 TODO 注释。
- 5. 添加一条语句，将消息 "Matrix 1 + Matrix 2." 写入控制台。
- 6. 添加一条语句，创建名为 matrix3 的新 Matrix 对象，并用 matrix1 和 matrix2 对象的和填充它。
- 7. 添加代码，将 matrix3 矩阵的内容写入控制台，后跟一个空行。
- 8. 添加一条语句，将消息 "Matrix 1 - Matrix 2." 写入控制台。
- 9. 添加代码，创建名为 matrix4 的新 Matrix 对象，并用 matrix1 和 matrix2 对象之间的差值（用 matrix1 减去 matrix2）填充它。
- 10. 添加代码，将 matrix4 矩阵的内容写入控制台，后跟一个空行。
- 11. 添加一条语句，将消息 "Matrix 1 × Matrix 2." 写入控制台。
- 12. 添加代码，创建名为 matrix5 的新 Matrix 对象，并用 matrix1 和 matrix2 对象的乘积填充它。
- 13. 添加代码，将 matrix5 矩阵的内容写入控制台，后跟一个空行。
- 14. 生成解决方案并纠正任何错误。

### 任务 3：使用测试 harness 测试矩阵运算符

- 1. 启动 Exercise3TestHarness 应用程序。
- 2. 验证控制台输出是否正确。输出应类似于以下内容。

