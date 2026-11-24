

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
                {
                    temp += matrix1.data[x, z] * matrix2.data[z, y];
                }
                newMatrix.data[x, y] = temp;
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

- 8. 生成解决方案并更正任何错误：
- 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## 练习 3：测试 Matrix 类型的运算符

### 任务 1：将测试 harness 添加到解决方案

本实验的测试 harness 应用程序是一个简单的控制台应用程序，旨在测试 Matrix 类的功能。它不包含任何异常处理，以确保不会隐藏由您开发的类抛出的任何异常。

- 1. 将测试 harness 添加到解决方案。测试 harness 是一个名为 Exercise3TestHarness 的项目，位于 E:\Labfiles\Lab 10\Lab C\Ex3\Starter\Exercise3TestHarness 文件夹中。

- a. 在“解决方案资源管理器”中，右键单击“解决方案 'Module 10'”节点，指向“添加”，然后单击“现有项目”。
- b. 在“添加现有项目”对话框中，移到 E:\Labfiles\Lab 10\Lab C\Ex3\Starter\Exercise3TestHarness 文件夹，单击 Exercise3TestHarness 项目文件，然后单击“打开”。
- 2. 将 Exercise3TestHarness 项目设置为解决方案的启动项目：
- 在“解决方案资源管理器”中，右键单击 Exercise3TestHarness，然后单击“设为启动项目”。

### 任务 2：添加代码以测试 Matrix 类中的运算符

- 1. 审阅任务列表：
- a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
- b. 如果“任务列表”显示“用户任务”，在下拉列表框中单击“注释”。
- 2. 打开 Program.cs 文件：
- 在“解决方案资源管理器”中，双击 Program.cs。
- 3. 审阅 Main 方法。

此方法创建两个名为 matrix1 和 matrix2 的 3x3 方阵，并用示例数据填充它们。然后该方法使用 ToString 方法将它们的内容显示到控制台。

- 4. 删除 TODO 注释：
- 删除以下代码行。

```
// TODO: Add code to test the operators in the Matrix class.
```

- 5. 添加一条语句，将消息 "Matrix 1 + Matrix 2:" 写入控制台。

您的代码应类似于以下代码示例。

```
Console.WriteLine("Matrix 1 + Matrix 2 :");
```

- 6. 添加一条语句，创建名为 matrix3 的新 Matrix 对象，并用 matrix1 和 matrix2 对象的和填充它。

您的代码应类似于以下代码示例。

```
Matrix matrix3 = matrix1 + matrix2;
```

- 7. 添加代码，将 matrix3 矩阵的内容写入控制台，后跟一个空行。
您的代码应类似于以下代码示例。

```
Console.WriteLine(matrix3.ToString());
Console.WriteLine();
```

- 8. 添加一条语句，将消息 "Matrix 1 - Matrix 2" 写入控制台。
您的代码应类似于以下代码示例。

```
Console.WriteLine("Matrix 1 - Matrix 2 :");
```

- 9. 添加代码，创建名为 matrix4 的新 Matrix 对象，并用 matrix1 和 matrix2 对象之间的差值（用 matrix1 减去 matrix2）填充它。
您的代码应类似于以下代码示例。

```
Matrix matrix4 = matrix1 - matrix2;
```

- 10. 添加代码，将 matrix4 矩阵的内容写入控制台，后跟一个空行。
您的代码应类似于以下代码示例。

```
Console.WriteLine(matrix4.ToString());
Console.WriteLine();
```

- 11. 添加一条语句，将消息 "Matrix 1 x Matrix 2." 写入控制台。
您的代码应类似于以下代码示例。

```
Console.WriteLine("Matrix 1 x 2 :");
```

- 12. 添加代码，创建名为 matrix5 的新 Matrix 对象，并用 matrix1 和 matrix2 对象的乘积填充它。
您的代码应类似于以下代码示例。

```
Matrix matrix5 = matrix1 * matrix2;
```

- 13. 添加代码，将 matrix5 矩阵的内容写入控制台，后跟一个空行。

您的代码应类似于以下代码示例。

```
Console.WriteLine(matrix5.ToString());
Console.WriteLine();
```

- 14. 生成解决方案并更正任何错误：
- 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

### 任务 3：使用测试 harness 测试矩阵运算符

- 1. 启动 Exercise3TestHarness 应用程序：
- 在“调试”菜单上，单击“启动不调试”。

- 2. 验证控制台输出是否正确。输出应类似于以下内容。

```
Matrix 1:
1 2 3
4 5 6
7 8 9

Matrix 2:
9 8 7
6 5 4
3 2 1

Matrix 1 + 2:
10 10 10
10 10 10
10 10 10

Matrix 1 - 2:
-8 -6 -4
-2 0 2
4 6 8

Matrix 1 x 2:
30 24 18
84 69 54
138 114 90
```

- 3. 关闭控制台窗口。

- 4. 关闭 Visual Studio：
- 在 Visual Studio 中，在“文件”菜单上，单击“退出”。

## 解耦方法和处理事件

### 实验 11：解耦方法和处理事件

## 练习 1：引发和处理事件

### 任务 1：打开 Events 解决方案

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。
- 2. 打开 Microsoft Visual Studio 2010：
- 单击“开始”，指向“所有程序”，单击 Microsoft Visual Studio 2010，然后再次单击 Microsoft Visual Studio 2010。
- 3. 打开 E:\Labfiles\Lab 11\Ex1\Starter 文件夹中的 Events 解决方案：
- a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
- b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 11\Ex1\Starter 文件夹，单击 Events.sln，然后单击“打开”。

### 任务 2：创建扩展 IMeasuringDevice 接口的新接口

- 1. 在 MeasuringDevice 项目中，添加一个名为 IEventEnabledMeasuringDevice 的新接口，文件名为 IEventEnabledMeasuringDevice.cs：
- a. 在“解决方案资源管理器”中，右键单击 MeasuringDevice 项目，指向“添加”，然后单击“新建项”。
- b. 在“添加新项 - MeasuringDevice”对话框中，在“已安装的模板”下，单击“代码”，在模板列表中单击“接口”。
- c. 在“名称”框中，键入 IEventEnabledMeasuringDevice.cs，然后单击“添加”。

注：创建扩展现有接口的新接口是良好的编程实践，因为它保留了原始接口的结构，以便与预先存在的代码保持向后兼容。所有预先存在的代码都可以引用原始接口，而新代码可以引用新接口并利用任何新功能。

- 2. 修改接口定义，使 IEventEnabledMeasuringDevice 接口扩展 IMeasuringDevice 接口。

您的代码应类似于以下代码示例。

```
...
interface IEventEnabledMeasuringDevice : IMeasuringDevice
{
}
...
```

- 3. 在 IEventEnabledMeasuringDevice 接口中，使用基础 EventHandler 委托添加名为 NewMeasurementTaken 的事件。

您的代码应类似于以下代码示例。

```
...
interface IEventEnabledMeasuringDevice : IMeasuringDevice
{
    event EventHandler NewMeasurementTaken;
}
...
```

- 4. 生成应用程序以使 Microsoft IntelliSense 反映您的更改：
- 在“生成”菜单上，单击“生成解决方案”，然后更正任何错误。

### 任务 3：将 NewMeasurementTaken 事件添加到 MeasureDataDevice 类

- 1. 审阅任务列表：
- a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
- b. 如果“任务列表”显示“用户任务”，在下拉列表框中单击“注释”。
- 2. 找到“TODO - 修改类定义以实现扩展接口”任务，然后双击此任务。此任务位于 MeasureDataDevice 类文件中。

