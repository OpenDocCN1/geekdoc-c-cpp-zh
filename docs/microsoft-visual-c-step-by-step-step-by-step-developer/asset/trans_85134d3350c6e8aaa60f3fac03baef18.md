

DoWorkWithData 方法接受三个参数：两个 int 和一个 float。现在假设你想提供一个仅接受两个参数的 DoWorkWithData 实现：intData 和 floatData。你可以像这样重载该方法：

```
public void DoWorkWithData(int intData, float floatData)
{
    ...
}
```

如果你编写调用 DoWorkWithData 方法的语句，可以提供两个或三个适当类型的参数，编译器将使用类型信息来确定调用哪个重载：

```
int arg1 = 99;
float arg2 = 100.0F;
int arg3 = 101;
DoWorkWithData(arg1, arg2, arg3); // Call overload with three parameters
DoWorkWithData(arg1, arg2);       // Call overload with two parameters
```

然而，假设你想实现两个额外的 DoWorkWithData 版本，它们仅接受第一个参数和第三个参数。你可能会尝试这样做：

```
public void DoWorkWithData(int intData)
{
    ...
}
public void DoWorkWithData(int moreIntData)
{
    ...
}
```

这里的问题是，这两个重载在编译器看来是相同的。你的代码将无法编译，而是生成错误 "Type 'typename' already defines a member called 'DoWorkWithData' with the same parameter types"。要理解为什么会这样，请思考如果这段代码合法会发生什么。请考虑以下语句：

```
int arg1 = 99;
int arg3 = 101;
DoWorkWithData(arg1);
DoWorkWithData(arg3);
```

对 DoWorkWithData 的调用将调用哪个重载或哪些重载？使用可选参数和命名参数可以帮助解决这个问题。

## 定义可选参数

在定义方法时，为参数提供默认值即可指定该参数为可选参数。使用赋值运算符指示默认值。在接下来显示的 optMethod 方法中，第一个参数是必需的，因为它未指定默认值，但第二个和第三个参数是可选的：

```
void optMethod(int first, double second = 0.0, string third = "Hello") {
    ...
}
```

必须在任何可选参数之前指定所有必需参数。

调用接受可选参数的方法与调用任何其他方法的方式相同。你指定方法名并提供所需的参数。接受可选参数的方法的区别在于，你可以省略相应的参数，方法在运行时将使用默认值。在以下示例中，对 optMethod 方法的第一次调用为所有三个参数提供了值。第二次调用仅指定两个参数，这些值应用于第一个和第二个参数。当方法运行时，第三个参数将接收默认值 "Hello"。

```
optMethod(99, 123.45, "World"); // Arguments provided for all three parameters
optMethod(100, 54.321); // Arguments provided for first two parameters only
```

## 传递命名参数

默认情况下，C# 使用方法调用中每个参数的位置来确定该参数适用于哪个参数。因此，前一节中显示的 OptMethod 方法的第二个示例将两个参数传递给方法中的第一个和第二个参数，因为这是它们在方法声明中出现的顺序。

使用 C#，你也可以按名称指定参数。此功能允许你以不同的顺序传递参数。要将参数作为命名参数传递，请指定参数名称，后跟冒号和要使用的值。以下示例执行与前一节中显示的相同的功能，只是参数是按名称指定的：

```
optMethod(first : 99, second : 123.45, third : "World");
optMethod(first : 100, second : 54.321);
```

命名参数使你能够以任何顺序传递参数。你可以像这里所示那样重写调用 optMethod 方法的代码：

```
optMethod(third : "World", second : 123.45, first : 100);
optMethod(second : 54.321, first : 100);
optMethod(third : "World", second : 34.321, first : 100);
```

此功能还使你能够省略参数。例如，你可以调用 optMethod 方法，仅为第一个和第三个参数指定值，并为第二个参数使用默认值，如下所示：

```
optMethod(first : 99, third : "World");
```

此外，你可以混合使用位置参数和命名参数。但是，如果使用此技术，必须在第一个命名参数之前指定所有位置参数。

```
optMethod(99, third : "World"); // First argument is positional
```

## 使用可选参数和命名参数消除歧义

使用可选参数和命名参数可能会在代码中产生一些可能的歧义。你必须了解编译器如何解决这些歧义；否则，你可能会发现应用程序以意外的方式运行。

假设你将 optMethod 方法定义为重载方法，如以下示例所示：

```
void optMethod(int first, double second = 0.0, string third = "Hello")
{
    ...
}

void optMethod(int first, double second = 1.0, string third = "Goodbye", int fourth = 100 )
{
    ...
}
```

这是完全合法的 C# 代码，遵循重载方法的规则。编译器可以区分这些方法，因为它们具有不同的参数列表。但是，如以下示例所示，如果你尝试调用 optMethod 方法并省略一个或多个可选参数对应的某些参数，可能会出现问题：

```
optMethod(1, 2.5, "World");
```

同样，这是完全合法的代码，但它运行 optMethod 方法的哪个版本？答案是与方法调用最匹配的版本，因此代码调用接受三个参数的方法，而不是接受四个参数的版本。这很合理，那么请考虑这个：

```
optMethod(1, fourth : 101);
```

在此代码中，对 optMethod 的调用省略了第二个和第三个参数的参数，但按名称指定了第四个参数。只有一个版本的 optMethod 匹配此调用，因此这不是问题。不过，下一个示例会让你思考：

```
optMethod(1, 2.5);
```

这一次，optMethod 方法的两个版本都不完全匹配提供的参数列表。optMethod 方法的两个版本都为第二个、第三个和第四个参数提供了可选参数。那么，此语句是调用接受三个参数的 optMethod 版本并为第三个参数使用默认值，还是调用接受四个参数的 optMethod 版本并为第三个和第四个参数使用默认值？答案是两者都不是。这是一个无法解决的歧义，编译器不允许你编译应用程序。

如果你尝试调用 optMethod 方法，如以下任何语句所示，也会出现同样的情况并产生相同的结果：

```
optMethod(1, third : "World");
optMethod(1);
optMethod(second : 2.5, first : 1);
```

在本章的最后一个练习中，你将重新访问 DailyRate 项目，并练习实现接受可选参数的方法以及使用命名参数调用它们。你还将测试 C# 编译器解决涉及可选参数和命名参数的方法调用的常见示例。

## 定义和调用接受可选参数的方法

- 1. 使用 Visual Studio 2022，打开 DailyRate 解决方案，它位于你的文档文件夹中的 \\Microsoft Press\\ VSCS\(Chapter 3)\\DailyRate Using Optional Parameters 文件夹中。

- 2. 在解决方案资源管理器中，在 DailyRate 项目中，双击文件 Program.cs 以在代码和文本编辑器窗口中显示程序的代码。

此版本的应用程序除了 Main 方法和 run 方法的骨架版本外为空。

- 3. 在 Program 类中，在 run 方法之后添加 calculateFee 方法。这是你在上一组练习中实现的同一版本的方法，只是它接受带有默认值的两个可选参数。该方法还会打印一条消息，指示调用了 calculateFee 方法的哪个版本。（你将在以下步骤中添加此方法的重载实现）：

```
private double calculateFee(double dailyRate = 500.0, int noOfDays = 1)
{
    Console.WriteLine("calculateFee using two optional parameters");
    return dailyRate * noOfDays;
}
```

- 4. 向 Program 类添加 calculateFee 方法的另一个实现，如以下代码所示。此版本接受一个名为 dailyRate 的可选参数，类型为 double。方法体计算并仅返回单天的费用。

```
private double calculateFee(double dailyRate = 500.0)
{
    Console.WriteLine("calculateFee using one optional parameter");
    int defaultNoOfDays = 1;
    return dailyRate * defaultNoOfDays;
}
```

