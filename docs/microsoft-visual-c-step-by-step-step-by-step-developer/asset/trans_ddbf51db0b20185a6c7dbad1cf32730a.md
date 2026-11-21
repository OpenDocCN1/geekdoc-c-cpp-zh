

- 5. 向 Program 类添加 calculateFee 方法的第三个实现。此版本不接受任何参数，并为日费率和天数使用硬编码值。

```csharp
private double calculateFee()
{
    Console.WriteLine("calculateFee using hardcoded values");
    double defaultDailyRate = 400.0;
    int defaultNoOfDays = 1;
    return defaultDailyRate * defaultNoOfDays;
}
```

- 6. 在 run 方法开头，添加以下加粗的语句，这些语句调用 calculateFee 并显示结果：

```csharp
public void run()
{
    double fee = calculateFee();
    Console.WriteLine("Fee is {fee}");
}
```

> 提示 你可以从调用方法的语句中快速查看方法的定义。为此，右键单击方法调用，然后选择“查看定义”。以下图像显示了 calculateFee 方法的“查看定义”窗口。如果你的代码分散在多个文件中，或者即使在同一文件中但文件非常长，此功能都非常有用。

![](img/9e8943a8ec32fe260d556824a524bdf0_137_0.png)

- 7. 在 **调试** 菜单上，选择 **不启动调试** 以生成并运行程序。

程序在控制台窗口中运行并显示以下消息：

```
calculateFee using hardcoded values
Fee is 400
```

run 方法调用了不接受参数的 calculateFee 版本，而不是接受可选参数的任何实现，因为该版本与方法调用最匹配。

按任意键关闭控制台窗口并返回到 Visual Studio。

- 8. 在 run 方法中，修改调用 calculateFee 的语句，使其与此处显示的加粗代码匹配：

```csharp
public void run()
{
    double fee = calculateFee(650.0);
    Console.WriteLine("Fee is {fee}");
}
```

- 9. 在 **调试** 菜单上，选择 **不启动调试** 以生成并运行程序。

程序显示以下消息：

```
calculateFee using one optional parameter
Fee is 650
```

这次，run 方法调用了接受一个可选参数的 calculateFee 版本。与之前一样，这是与方法调用最匹配的版本。

- 10. 按任意键关闭控制台窗口并返回到 Visual Studio。

- 11. 在 run 方法中，再次修改调用 calculateFee 的语句，如以下加粗代码所示：

```csharp
public void run()
{
    double fee = calculateFee(500.0, 3);
    Console.WriteLine("Fee is {fee}");
}
```

- 12. 在 **调试** 菜单上，选择 **不启动调试** 以生成并运行程序。

程序显示以下消息：

```
calculateFee using two optional parameters
Fee is 1300
```

如你从前两个案例中可能预期的那样，run 方法调用了接受两个可选参数的 calculateFee 版本。

- 13. 按任意键关闭控制台窗口并返回到 Visual Studio。

- 14. 在 run 方法中，修改调用 calculateFee 的语句并按名称指定 dailyRate 参数：

```csharp
public void run()
{
    double fee = calculateFee(dailyRate : 375.0);
    Console.WriteLine("Fee is {fee}");
}
```

- 15. 在调试菜单上，选择不启动调试以生成并运行程序。

程序显示以下消息：

```
calculateFee using one optional parameter
Fee is 375
```

与之前一样，run 方法调用了接受一个可选参数的 calculateFee 版本。将代码更改为使用命名参数不会更改编译器在此示例中解析方法调用的方式。

- 16. 按任意键关闭控制台窗口并返回到 Visual Studio。

- 17. 在 run 方法中，修改调用 calculateFee 的语句并按名称指定 noOfDays 参数。

```csharp
public void run()
{
    double fee = calculateFee(noOfDays : 4);
    Console.WriteLine("Fee is {fee}");
}
```

- 18. 在调试菜单上，选择不启动调试以生成并运行程序。

程序显示以下消息：

```
calculateFee using two optional parameters
Fee is 2000
```

这次，run 方法调用了接受两个可选参数的 calculateFee 版本。方法调用省略了第一个参数（dailyRate）并按名称指定了第二个参数。接受两个可选参数的 calculateFee 方法版本是唯一与调用匹配的版本。

- 19. 按任意键关闭控制台窗口并返回到 Visual Studio。

- 20. 修改接受两个可选参数的 calculateFee 方法的实现。将第一个参数的名称更改为 theDailyRate，并更新 return 语句以匹配以下代码中显示的加粗内容：

```csharp
private double calculateFee(double theDailyRate = 500.0, int noOfDays = 1)
{
    Console.WriteLine("calculateFee using two optional parameters");
    return theDailyRate * noOfDays;
}
```

- 21. 在 run 方法中，修改调用 calculateFee 的语句并按名称指定 theDailyRate 参数。

```csharp
public void run()
{
    double fee = calculateFee(theDailyRate : 375.0);
    Console.WriteLine("Fee is {fee}");
}
```

- 22. 在 **调试** 菜单上，选择 **不启动调试** 以生成并运行程序。

程序显示以下消息：

```
calculateFee using two optional parameters
Fee is 375
```

上次你指定了费用但未指定日费率（步骤 14），run 方法调用了接受一个可选参数的 calculateFee 版本。这次，run 方法调用了接受两个可选参数的 calculateFee 版本。在此情况下，使用命名参数更改了编译器解析方法调用的方式。如果你指定命名参数，编译器会将参数名称与方法声明中指定的参数名称进行比较，并选择具有匹配名称的参数的方法。如果你在调用 calculateFee 方法时将参数指定为 aDailyRate : 375.0，程序将无法编译，因为没有任何版本的方法具有与该名称匹配的参数。

- 23. 按任意键关闭控制台窗口并返回到 Visual Studio。

## 摘要

在本章中，你学习了如何定义方法来实现命名代码块。你了解了如何将参数传递给方法以及如何从方法返回数据。你还了解了如何调用方法、传递参数并获取返回值。你学习了如何定义具有不同参数列表的重载方法，并了解了变量的作用域如何确定其可访问位置。然后，你使用 Visual Studio 2022 调试器逐行执行代码。最后，你学习了如何编写接受可选参数的方法以及如何使用命名参数调用方法。

- 如果你想继续学习下一章，请保持 Visual Studio 2022 运行并转到第 4 章，“使用决策语句”。
- 如果你想现在退出 Visual Studio 2022，请在“文件”菜单上选择“退出”。如果看到保存对话框，请选择“是”并保存项目。

## 快速参考

| 要执行的操作 | 操作方法 |
|---|---|
| 声明方法 | 在类中编写方法。指定方法名称、参数列表和返回类型，后跟大括号之间的方法体。例如：int addValues(int leftHandSide, int rightHandSide) { ... } |
| 从方法内返回值 | 在方法内编写 return 语句。例如：return leftHandSide + rightHandSide; |
| 从方法内返回多个值 | 编写返回元组的 return 语句。例如：return (division, remainder); |
| 在方法结束前从方法返回 | 在方法内编写 return 语句。例如：return; |
| 定义表达式主体方法 | 使用 => 序列，后跟定义方法主体的表达式和一个分号。例如：double calculateFee(double dailyRate, int noOfDays) => dailyRate * noOfDays; |
| 调用方法 | 编写方法名称，后跟括号内的任何参数。例如：addValues(39, 3); |
| 调用返回元组的方法 | 按前面所示调用方法，但将结果赋给括号内的一组变量。返回元组的每个值应有一个变量。例如：int division, remainder; (division, remainder) = divide(leftHandSide, rightHandSide); |
| 使用生成方法存根向导 | 右键单击对方法的调用，然后选择“生成方法存根”。 |
| 创建嵌套方法 | 在另一个方法的主体内定义方法。例如：long CalculateFactorial(string input) { ... long factorial (int dataValue) { if (dataValue == 1) { return 1; } else return dataValue * factorial(dataValue - 1); } ... } |
| 显示调试工具栏 | 在“视图”菜单上，指向“工具栏”，然后选择“调试”。 |
| 逐过程进入方法 | 在调试工具栏上，选择“逐过程进入”。或者在“调试”菜单上，选择“逐过程进入”。 |
| 逐过程退出方法 | 在调试工具栏上，选择“逐过程退出”。或者在“调试”菜单上，选择“逐过程退出”。 |
| 为方法指定可选参数 | 在方法声明中为参数提供默认值。例如：void octMethod(int first, double second = 0.0, string third = "Hello") { ... } |
| 将方法参数作为命名参数传递 | 在方法调用中指定参数名称。例如：octMethod(first : 100, third : "world"); |

