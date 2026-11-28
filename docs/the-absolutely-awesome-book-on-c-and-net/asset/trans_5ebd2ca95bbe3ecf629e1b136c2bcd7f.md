
自 1.0 版本以来，C# 一直是 .NET 开发的主要语言，但此后它已经走过了很长一段路。得益于逐版本添加的功能，它始终与编程世界的新趋势保持同步，并且仍然是这期间出现的新语言的良好替代选择。

## Q78. 我真的应该开始使用哪些 C# 6 功能？

C# 6.0 中的更改使该语言不那么冗长。其中大多数影响类成员的声明和表达式的构建。

但哪些对代码的可维护性和可读性有最积极的影响？

在适用的情况下，你应该立即开始在代码库中使用以下新功能：

-   nameof 运算符，
-   null 条件运算符，
-   以及在 catch 和 finally 块中支持 await。

我强烈建议你甚至将它们应用到现有代码中。

基类库有时期望你在代码中将符号名称（例如属性和参数名称）作为字符串字面量，例如当你的类实现 INotifyPropertyChanged 接口或抛出 ArgumentException 时：

```
public int GetFibonacciNumberBefore(int n)
{
    if (n < 0)
    {
        throw new ArgumentException("Negative value not allowed", "n");
    }

    // TODO: calculate Fibonacci number
    return n;
}
```

当你重命名 n 参数时，你需要记得同时更改字符串字面量——编译器不会对此发出警告。C# 6.0 中的 nameof 运算符是此问题的完美解决方案：nameof(n) 调用仍会编译为字符串字面量，但你不需要在源代码级别使用任何字符串常量：

```
public int GetFibonacciNumberAfter(int n)
{
    if (n < 0)
    {
        throw new ArgumentException("Negative value not allowed",
            nameof(n));
    }

    // TODO: calculate Fibonacci number
    return n;
}
```

现在，如果你忘记重命名 nameof 运算符中的参数用法，编译器不仅会警告你，而且 Visual Studio 中的重命名重构也会自动为你重命名它。

每当你想调用类上的属性或方法时，你必须事先确保实例不为 null，否则可怕的 NullReferenceException 将在运行时抛出。这可能导致大量琐碎代码，仅仅是为了检查值不为 null：

```
public int GetStringLengthBefore(string arg)
{
    return arg != null ? arg.Length : 0;
}
```

Null 条件运算符可以替换所有此类 null 检查代码：

```
public int GetStringLengthAfter(string arg)
{
    return arg?.Length ?? 0;
}
```

上述代码中的 arg?.Length 表达式在 arg 不为 null 时将求值为 arg.Length；否则，它将求值为 null。你甚至可以连续级联多个调用：

```
public string FirstItemAsString<T>(List<T> list) where T : class
{
    return list?.FirstOrDefault()?.ToString();
}
```

如果 list 或 list.FirstOrDefault() 为 null，list?.FirstOrDefault()?.ToString() 表达式将求值为 null，并且永远不会抛出异常。

Null 条件运算符不限于属性和方法。它也适用于委托，但你不能直接调用委托，而需要调用其 Invoke 方法：

```
public event PropertyChangedEventHandler PropertyChanged;
private void NotifyPropertyChangedAfter(string propertyName)
{
    PropertyChanged?.Invoke(this, new
    PropertyChangedEventArgs(propertyName));
}
```

以这种方式实现事件还可确保它们是线程安全的，这与 C# 以前版本中的朴素实现不同：

```
private void NotifyPropertyChangedBefore(string propertyName)
{
    if (PropertyChanged != null)
    {
        PropertyChanged(this, new
        PropertyChangedEventArgs(propertyName));
    }
}
```

在多线程场景中，上述代码可能抛出 NullReferenceException。这是指如果另一个线程在第一个线程检查事件是否为 null 之后、但在调用委托之前移除了最后一个剩余的事件处理程序。为避免这种情况，需要在检查 PropertyChanged 是否为 null 之前将其存储到局部变量中。C# 6.0 中的 null 条件运算符会自动处理这一点。

C# 5 中引入的 async 和 await 关键字使异步编程变得容易得多。现在，无需为每个异步方法调用创建回调，所有代码都可以放在单个 async 方法中，由编译器而不是开发人员创建必要的管道代码。

不幸的是，await 关键字在 catch 和 finally 块中不受支持。这在从错误处理块调用异步方法时带来了额外的复杂性：

```
public async Task HandleAsyncBefore(AsyncResource resource, bool throwException)
{
    Exception exceptionToLog = null;
    try
    {
        await resource.OpenAsync(throwException);
    }
    catch (Exception exception)
    {
        exceptionToLog = exception;
    }
    if (exceptionToLog != null)
    {
        await resource.LogAsync(exceptionToLog);
    }
}
```

为了等待异步方法，必须在 catch 块之外调用它。这是确保它在执行任何后续代码（或退出调用方法，如上面的示例）之前完成的唯一方法。

当然，如果你想重新抛出异常并保留堆栈跟踪，它会变得更加复杂。

使用 C# 6.0，不再需要这些——异步方法可以简单地在 catch 和 finally 块中等待：

```
public async Task HandleAsync(AsyncResource resource, bool throwException)
{
    try
    {
        await resource.OpenAsync(throwException);
    }
    catch (Exception exception)
    {
        await resource.LogAsync(exception);
    }
    finally
    {
        await resource.CloseAsync();
    }
}
```

编译器将自行创建所有必要的管道代码，你可以确信它会正确工作。

## Q79. C# 7 中元组支持发生了怎样的变化？

元组最初在 .NET Framework 4 中引入，作为与已经原生支持元组类型的动态语言（例如 Python）更简单互操作的功能。

当时，基类库中添加了泛型 Tuple 类，可用于表示元组类型：

```csharp
public Tuple<int, int> Stocktake(IEnumerable<IWeapon> weapons)
{
    var weight = 0;
    var count = 0;
    foreach (var weapon in weapons)
    {
        weight += weapon.Weight;
        count++;
    }
    return new Tuple<int, int>(weight, count);
}
```

Tuple 使用起来不方便，因为无法为其各个元素命名。它们始终表示为具有固定名称 Item1、Item2 等的预定义属性。这使得使用元组的代码过于难以理解：

```
var inventory = warehouse.Stocktake(weapons);
Console.WriteLine($"Inventory weight: {inventory.Item1}, item count: {inventory.Item2}");
```

要确定上面 inventory Tuple 中的 Item1 和 Item2 具体意味着什么，你需要查看 Stocktake 方法的实现。

Tuple 被实现为类这一事实也影响了性能。每当需要从方法返回元组时，都会在堆上创建一个新的 Tuple 实例。如果这样的方法在紧凑循环中频繁调用，它会很快导致垃圾回收器必须清理所有已创建的实例。

在 C# 7.0 中，元组支持从头重新实现。

这次，使用 ValueTuple 结构体代替 Tuple 类。由于它是值类型而不是引用类型，因此它总是在堆栈上分配。因此，它甚至可以在性能关键的代码中使用，因为不再需要垃圾回收来释放已分配的内存。

这还不是新元组支持相对于旧支持的唯一优势。

现在各个元组元素可以具有自定义名称：

```
public (int weight, int count) Stocktake(IEnumerable<IWeapon> weapons)
{
    var weight = 0;
    var count = 0;
    foreach (var weapon in weapons)
    {
        weight += weapon.Weight;
        count++;
    }
    return (weight, count);
}
```

当然，之后也可以使用这些名称来引用这些元素：
