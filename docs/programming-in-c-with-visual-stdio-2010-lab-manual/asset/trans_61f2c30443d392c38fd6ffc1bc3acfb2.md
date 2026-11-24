
这些列表框已包含在用户界面中；它们出现在窗口的下半部分。用户可以选择这些列表框中的值以更改所显示图表的外观。

你的代码应类似于以下代码示例。

```
...
if (sender == findGCD) // Euclid and Stein for two integers and graph
{
    ...

    // Get the preferred colors and orientation
    string selectedEuclidColor =
        ((ListBoxItem)this.euclidColor.SelectedItem).
        Content.ToString();
    string selectedSteinColor =
        ((ListBoxItem)this.steinColor.SelectedItem).
        Content.ToString();

    Orientation orientation;
    if (this.chartOrientation.SelectedIndex == 0)
    {
        orientation = Orientation.Vertical;
    }
    else
    {
        orientation = Orientation.Horizontal;
    }

    DrawGraph(timeEuclid, timeStein, orientation: orientation,
        colorStein: selectedSteinColor,
        colorEuclid: selectedEuclidColor);
}
...
```

- 3. 生成解决方案并更正任何错误：
  - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

- 4. 运行 GreatestCommonDivisor 应用程序：
  - 在“调试”菜单上，单击“开始调试”。

- 5. 在 GreatestCommonDivisor 应用程序的 MainWindow 窗口中，在前两个框中键入值 298467352 和 569484。

- 6. 在 Euclid 列表框中选择 Green，在 Stein 列表框中选择 Black，在 Orientation 框中选择 Horizontal，然后单击 Find GCD (2 Integers)。图表应按指定的颜色和方向显示。

- 7. 关闭 GreatestCommonDivisor 应用程序：
  - 在“调试”菜单上，单击“停止调试”。

## 练习 5：求解联立方程（可选）

### 任务 1：打开入门项目

- 1. 在 E:\Labfiles\Lab 3\Ex5\Starter 文件夹中打开 SimultaneousEquations 解决方案。
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 3\Ex5\Starter 文件夹，单击 SimultaneousEquations.sln，然后单击“打开”。

- 2. 打开 MainWindow.xaml 文件：
  - 在“解决方案资源管理器”中，展开 GaussianElimination 项目，然后双击 MainWindow.xaml。

这是与之前练习所用应用程序不同的应用程序。它是一个 WPF 应用程序，使用户能够输入包含四个变量（w、x、y 和 z）的四个联立方程的系数，然后使用高斯消元法求解这些方程的解。结果显示在屏幕的下半部分。

### 任务 2：创建用于复制数组的方法

- 1. 打开 Gauss.cs 文件：
  - 在“解决方案资源管理器”中，双击 Gauss.cs。

此文件包含一个名为 Gauss 的类，该类提供一个名为 SolveGaussian 的方法。该方法接受两个数组作为参数：

- 一个二维 double 值数组，包含用户为每个方程指定的变量 w、x、y 和 z 的系数。
- 一个 double 值数组，包含用户指定的每个方程的结果（等号右侧的值）。

该方法返回一个 double 值数组，该数组将填充为提供这些方程解的 w、x、y 和 z 的值。

你将在本练习中实现此方法的主体。

- 2. 在 Gauss 类中，找到 TODO Exercise 5, Task 2 注释。删除此注释，并声明一个名为 DeepCopy1D 的私有静态方法。该方法应接受并返回一个 double 数组。

SolveGaussian 方法将复制作为参数传入的数组，以避免更改用户提供的原始数据。

你的代码应类似于以下代码示例。

```
...
private static double[] DeepCopy1D(double[] array)
{
}
...
```

- 3. 在 DeepCopy1D 方法中，添加代码以创建传入方法的一维数组的深拷贝。你的代码应执行以下任务：

- a. 创建并初始化一个与传入数组具有相同列数的数组。
- b. 将作为参数传入的数组中的值复制到新数组中。
- c. 返回新数组。

你的代码应类似于以下代码示例。

```
...
private static double[] DeepCopy1D(double[] array)
{
    // Get dimensions
    int columns = array.GetLength(0);

    // Initialize a new array
    double[] newArray = new double[columns];

    // Copy the values
    for (int i = 0; i < columns; i++)
        newArray[i] = array[i];
    return newArray;
}
...
```

- 4. 在 Gauss 类中，声明另一个名为 DeepCopy2D 的私有静态方法。该方法应接受并返回一个二维 double 数组。你的代码应类似于以下代码示例。

```
...
private static double[,] DeepCopy2D(double[,] array)
{
...
```

- 5. 在 DeepCopy2D 方法中，添加代码以创建传入方法的二维数组的深拷贝。你的代码应执行以下操作：

- a. 创建并初始化一个与传入数组具有相同列数和行数的数组。
- b. 将作为参数传入的数组中的值复制到新数组中。
- c. 返回新数组。

你的代码应类似于以下代码示例。

```
...
private static double[,] DeepCopy2D(double[,] array)
{
    // Get dimensions
    int columns = array.GetLength(0);
    int rows = array.GetLength(1);

    // Initialize a new array
    double[,] newArray = new double[columns, rows];

    // Copy the values
    for (int i = 0; i < columns; i++)
    {
        for (int j = 0; j < rows; j++)
        {
            newArray[i,j] = array[i,j];
        }
    }
    return newArray;
}
...
```

### 任务 3：将方程转换为三角形形式

- 1. 在 SolveGaussian 方法中，使用 DeepCopy1D 和 DeepCopy2D 方法创建 rhs 和 coefficients 数组的深拷贝。

你的代码应类似于以下代码示例。

```
...
public static double[] SolveGaussian(double[,] coefficients,
double[] rhs)
{
    // TODO Exercise 5, Task 3
    // Make deep copies of the coefficients and rhs arrays
    double[,] a = DeepCopy2D(coefficients);
    double[] b = DeepCopy1D(rhs);

    ...
}
```

- 2. 找到“将方程转换为三角形形式”注释，并添加代码，将由 coefficients 和 rhs 数组的副本表示的方程转换为三角形形式。

注意：Gauss 类定义了一个名为 numberOfEquations 的常量整数，用于指定应用程序可以求解的系数数量。

你的代码应类似于以下代码示例。

```
...
// TODO Exercise 5, Task 3
// Convert the equations to triangular form
double x, sum;
for (int k = 0; k < numberOfEquations - 1; k++)
{
    try
    {
        for (int i = k + 1; i < numberOfEquations; i++)
        {
            x = a[i, k] / a[k, k];
            for (int j = k + 1; j < numberOfEquations; j++)
                a[i, j] = a[i, j] - a[k, j] * x;
            b[i] = b[i] - b[k] * x;
        }
    }
    catch (DivideByZeroException e)
    {
        Console.WriteLine(e.Message);
    }
}
...
```

### 任务 4：执行回代

- • 在 Gauss 类的 SolveGaussian 方法中，找到“执行回代并返回结果”注释，然后添加代码以执行回代。为此，你需要从只有一个未知数的方程开始逆向操作，并替换每个阶段计算出的值来求解其余方程。

你的代码应类似于以下代码示例。

```
...
// TODO Exercise 5, Task 4
// Perform the back substitution and return the result
b[numberOfEquations - 1] = b[numberOfEquations - 1] / a[numberOfEquations - 1, numberOfEquations - 1];
a[numberOfEquations - 1, numberOfEquations - 1];
for (int i = numberOfEquations - 2; i >= 0; i--)
{
    sum = b[i];
    for (int j = i + 1; j < numberOfEquations; j++)
        sum = sum - a[i, j] * b[j];
    b[i] = sum / a[i, i];
}
return b;
...
```

### 任务 5：测试解决方案

- 1. 打开 MainWindow.xaml.cs 文件：
  - 在“解决方案资源管理器”中，双击 MainWindow.xaml.cs。

- 2. 在 MainWindow 类中，找到 TODO Exercise 5, Step 5 注释，并添加代码以调用 SolveGaussian 方法。使用 coefficients 和 rhs 变量作为参数，并将 answers 数组设置为结果。

你的代码应类似于以下代码示例。

```
private void CmdSolve_Click(object sender, RoutedEventArgs e)
{
    ...
    // TODO Exercise 5, Step 5
    // Invoke the solveGaussian method
    answers = Gauss.SolveGaussian(coefficients, rhs);
    ...
}
```

- 3. 运行 GaussianElimination 应用程序：
  - 在“调试”菜单上，单击“开始调试”

- 4. 在 GaussianElimination 应用程序的 MainWindow 窗口中，输入以下方程，然后单击 Solve。

注意：如果以下方程中未指定 w、x、y 或 z 的值，请在相应文本中输入零。

```
2w + x - y + z = 8
-3w + x + 2y + z = -11
-2w + x - 2y = -3
3w - x + 2y - 2z = -5
```
