

- 5. 向 Sum 添加代码，如果 paramList 为 null，则引发 ArgumentException。
- Sum 方法现在应如下所示：

```csharp
public static int Sum(params int[] paramList)
{
    if (paramList == null)
    {
        throw new ArgumentException("Util.Sum: null parameter list");
    }
}
```

- 6. 向 Sum 方法添加代码，如果数组长度为 0，则引发 ArgumentException，如下面加粗所示：

```csharp
public static int Sum(params int[] paramList)
{
    if (paramList == null)
    {
        throw new ArgumentException("Util.Sum: null parameter list");
    }

    if (paramList.Length == 0)
    {
        throw new ArgumentException("Util.Sum: empty parameter list");
    }
}
```

如果数组通过这两项测试，下一步是将数组内的所有元素相加。

- 7. 可以使用 foreach 语句将所有元素相加。需要一个局部变量来保存运行总计。声明一个名为 sumTotal 的整数变量，并将其初始化为 0，位置紧承上一步的代码。向 Sum 方法添加一个 foreach 语句以遍历 paramList 数组。此 foreach 循环体应将数组中的每个元素加到 sumTotal。在方法末尾，使用 return 语句返回 sumTotal 的值，如下面加粗所示：

```csharp
class Util
{
    public static int Sum(params int[] paramList)
    {
        ...
        int sumTotal = 0;
        foreach (int i in paramList)
        {
            sumTotal += i;
        }
        return sumTotal;
    }
}
```

- 8. 在“生成”菜单上，单击“生成解决方案”。确认解决方案无任何错误生成。

## 测试 Util.Sum 方法

- 1. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。
- 2. 在“代码和文本编辑器”窗口中，找到 Program 类中的 DoWork 方法。
- 3. 向 DoWork 方法添加以下语句：
    Console.WriteLine(Util.Sum(null));
- 4. 在“调试”菜单上，单击“启动但不调试”。
    程序生成并运行，向控制台写入以下消息：
    Exception: Util.Sum: null parameter list
    这确认了方法中的第一个检查正常工作。
- 5. 按 Enter 键关闭程序并返回到 Visual Studio 2010。
- 6. 在“代码和文本编辑器”窗口中，按如下所示更改 DoWork 中对 Console.WriteLine 的调用：
    Console.WriteLine(Util.Sum());
    此次不带任何参数调用该方法。编译器将空参数列表转换为空数组。
- 7. 在“调试”菜单上，单击“启动但不调试”。
    程序生成并运行，向控制台写入以下消息：
    Exception: Util.Sum: empty parameter list
    这确认了方法中的第二个检查正常工作。
- 8. 按 Enter 键关闭程序并返回到 Visual Studio 2010。
- 9. 按如下所示更改 DoWork 中对 Console.WriteLine 的调用：
    Console.WriteLine(Util.Sum(10, 9, 8, 7, 6, 5, 4, 3, 2, 1));
- 10. 在“调试”菜单上，单击“启动但不调试”。
    验证程序生成、运行，并向控制台写入值 55。
- 11. 按 Enter 键关闭应用程序并返回到 Visual Studio 2010。

## 比较参数数组和可选参数

在第 3 章“编写方法和应用作用域”中，你了解了如何定义接受可选参数的方法。乍一看，使用参数数组的方法与接受可选参数的方法之间似乎存在一定的重叠。然而，两者之间存在根本差异：

- 接受可选参数的方法仍然具有固定参数列表，你无法传递任意参数列表。编译器生成代码，在方法运行前为任何缺失的参数向堆栈插入默认值，且该方法不知道调用者提供了哪些参数、哪些是编译器生成的默认值。
- 使用参数数组的方法实际上具有完全任意的参数列表，且没有任何参数带有默认值。此外，该方法可以确定调用者确切提供了多少个参数。

通常，对于可以接受任意数量参数（包括零个）的方法，你使用参数数组；而在不便于强制调用者为每个参数提供参数的情况下，才使用可选参数。

还有一个值得深思的最终问题。如果你定义一个接受参数列表的方法，并提供一个接受可选参数的重载，当调用语句中的参数列表同时匹配两个方法签名时，并不总是立即清楚会调用哪个版本的方法。你将在本章的最后一个练习中调查此场景。

## 比较 params 数组和可选参数

- 1. 返回到 Visual Studio 2010 中的 ParamsArray 解决方案，并在“代码和文本编辑器”窗口中显示 Util.cs 文件。
- 2. 向 Util 类中 Sum 方法的开头添加以下加粗显示的 Console.WriteLine 语句：

```csharp
public static int Sum(params int[] paramList)
{
    Console.WriteLine("Using parameter list");
    ...
}
```

- 3. 向 Util 类添加另一个 Sum 方法实现。此版本应接受四个默认值为 0 的可选 int 参数。在方法体中，输出消息“Using optional parameters”，然后计算并返回四个参数的和。完成的方法应如下所示：

```csharp
public static int Sum(int param1 = 0, int param2 = 0, int param3 = 0, int param4 = 0)
{
    Console.WriteLine("Using optional parameters");
    int sumTotal = param1 + param2 + param3 + param4;
    return sumTotal;
}
```

- 4. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。
- 5. 在 DoWork 方法中，注释掉现有代码并添加以下语句：

```csharp
Console.WriteLine(Util.Sum(2, 4, 6, 8));
```

此语句调用 Sum 方法，传递四个 int 参数。此调用同时匹配 Sum 方法的两个重载。

- 6. 在“调试”菜单上，单击“启动但不调试”以生成并运行应用程序。应用程序运行时，将显示以下消息：

```
Using optional parameters
20
```

- 7. 按 Enter 键并返回到 Visual Studio。
- 8. 在 DoWork 方法中，按如下所示更改调用 Sum 方法的语句：

```csharp
Console.WriteLine(Util.Sum(2, 4, 6));
```

- 9. 在“调试”菜单上，单击“启动但不调试”以生成并运行应用程序。应用程序运行时，将显示以下消息：

```
Using optional parameters
12
```

尽管方法签名与调用不完全匹配，编译器仍然生成了调用接受可选参数的方法的代码。在接受可选参数的方法与接受参数列表的方法之间进行选择时，C# 编译器将使用接受可选参数的方法。

- 10. 按 Enter 键并返回到 Visual Studio。
- 11. 在 DoWork 方法中，再次更改调用 Sum 方法的语句。

```csharp
Console.WriteLine(Util.Sum(2, 4, 6, 8, 10));
```

- 12. 在“调试”菜单上，单击“启动但不调试”以生成并运行应用程序。应用程序运行时，将显示以下消息：

```
Using parameter list
30
```

此次，参数数量多于接受可选参数的方法所指定的数量，因此编译器生成了调用接受参数数组的方法的代码。

- 13. 按 Enter 键并返回到 Visual Studio。

在本章中，你已学习如何使用 params 数组定义可以接受任意数量参数的方法。你还了解了如何使用 object 类型的 params 数组创建接受任意类型任意数量参数的方法。你还了解了如何

