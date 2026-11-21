

你可以将适当值类型的表达式直接赋值给可空变量。以下示例都是合法的：

```
int? i = null;
int j = 99;
i = 100; // Copy a value type constant to a nullable type
i = j; // Copy a value type variable to a nullable type
```

你应该注意，反之不成立。你不能将可空值赋给普通值类型变量。因此，根据前一示例中变量 i 和 j 的定义，以下语句不被允许：

```
j = i; // Illegal
```

如果你考虑到变量 i 可能包含 null，而 j 是不能包含 null 的值类型，那么这很合理。这也意味着，你不能将可空变量作为参数传递给期望普通值类型的方法。如果你还记得，前一练习中的 Pass.Value 方法期望一个普通 int 参数，因此以下方法调用无法编译：

```
int? i = 99;
Pass.Value(i); // Compiler error
```

## 了解可空类型的属性

可空类型公开了一对可用的属性，你在 Chapter 6，“管理错误和异常”中已经接触过它们。HasValue 属性指示可空类型是包含值还是为 null，你可以通过读取 Value 属性来检索非空可空类型的值，如下所示：

```
int? i = null;
...
if (i.HasValue)
{
    i = 99;
}
else
{
    Console.WriteLine(i.Value);
}
```

回顾 Chapter 4，“使用决策语句”中提到的，NOT 运算符 (!) 会对布尔值取反。这段代码片段测试可空变量 i，如果它没有值（即为 null），则赋值为 99；否则，显示变量的值。在此示例中，使用 HasValue 属性并不比直接测试 null 值更有优势。此外，读取 Value 属性是读取变量内容的一种冗长方式。然而，这些表面上的不足之处是因为 int? 是一种非常简单的可空类型。你可以创建更复杂的值类型，并用它们来声明可空变量，此时使用 HasValue 和 Value 属性的优势会更加明显。你将在 Chapter 9，“使用枚举和结构体创建值类型”中看到一些示例。

注意 可空类型的 Value 属性是只读的。你可以使用此属性读取变量的值，但不能修改它。要更新可空变量，请使用普通赋值语句。

## 使用 ref 和 out 参数

通常，当你将参数传递给方法时，对应的参数会使用参数的副本进行初始化。无论参数是值类型（如 int）、可空类型（如 int?）还是引用类型（如 WrappedInt），情况均如此。这种安排意味着，对参数的任何更改都不可能影响传入的参数值。例如，在以下代码中，输出到控制台的值是 42 而不是 43。DoIncrement 方法递增的是参数（arg）的副本，而不是原始参数。

```
static void DoIncrement(int param)
{
    param++;
}

static void Main()
{
    int arg = 42;
    DoIncrement(arg);
    Console.WriteLine(arg); // writes 42, not 43
}
```

在前一练习中，你已经看到，如果方法的参数是引用类型，则使用该参数所做的任何更改都会更改传入参数所引用的数据。关键点在于，虽然被引用的数据发生了变化，但作为参数传递的参数本身没有变化——它仍然引用同一个对象。换句话说，虽然可以通过参数修改参数所引用的对象，但无法修改参数本身（例如，将其设置为引用完全不同的对象）。大多数情况下，这种保证非常有用，有助于减少程序中的错误数量。不过，偶尔你可能希望编写一个确实需要修改参数的方法。C# 提供了 ref 和 out 关键字，以便你可以执行此操作。

## 创建 ref 参数

如果在参数前加上 ref 关键字，则该参数将成为实际参数的别名（或引用），而不是参数的副本。使用 ref 参数时，你对参数所做的任何操作也会作用于原始参数，因为参数和参数都引用同一个对象。当将参数作为 ref 参数传递时，你也必须在参数前加上 `ref` 关键字。这种语法为程序员提供了一个有用的视觉提示，表明参数可能会更改。以下是前一示例的再次展示，这次已修改为使用 `ref` 关键字：

```
static void DoIncrement(ref int param) // using ref
{
    param++;
}

static void Main()
{
    int arg = 42;
    DoIncrement(ref arg); // using ref
    Console.WriteLine(arg); // writes 43
}
```

这次，你将原始参数的引用（而不是原始参数的副本）传递给 `DoIncrement` 方法，因此该方法使用此引用所做的任何更改也会更改原始参数。这就是为什么控制台上显示的值是 43。

在使用变量之前必须先为其赋值的规则仍然适用于 `ref` 参数。例如，在以下示例中，`arg` 未初始化，因此此代码无法编译。这种失败的原因是 `DoIncrement` 内部的 `param++` 实际上是 `arg++`，而 `arg++` 仅在 `arg` 具有定义值时才被允许：

```
static void DoIncrement(ref int param)
{
    param++;
}

static void Main()
{
    int arg; // not initialized
    DoIncrement(ref arg);
    Console.WriteLine(arg);
}
```

## 创建 out 参数

编译器会检查 `ref` 参数在调用方法之前是否已赋值。但是，有时你可能希望方法来初始化参数。你可以使用 `out` 关键字来实现这一点。

`out` 关键字与 `ref` 关键字类似。你可以在参数前加上 `out` 关键字，使该参数成为参数的别名。与使用 `ref` 时一样，你对参数所做的任何操作也会作用于原始参数。当将参数传递给 `out` 参数时，你也必须在参数前加上 `out` 关键字。

关键字 out 是 output 的缩写。当将 out 参数传递给方法时，方法必须为其赋值。以下示例无法编译，因为 DoInitialize 未为 param 赋值：

```
static void DoInitialize(out int param)
{
    // Do nothing
}
```

但是，以下示例可以编译，因为 DoInitialize 现在为 param 赋值了：

```
static void DoInitialize(out int param)
{
    param = 42;
}
```

因为 out 参数必须由方法赋值，所以你可以在不初始化其参数的情况下调用方法。例如，以下代码调用 DoInitialize 来初始化变量 arg，然后在控制台上显示它：

```
static void DoInitialize(out int param)
{
    param = 42;
}

static void Main()
{
    int arg; // not initialized
    DoInitialize(out arg);
    Console.WriteLine(arg); // writes 42
}
```

你将在下一练习中检查 ref 参数。

## 使用 ref 参数

- 1. 返回 Visual Studio 2010 中的 Parameters 项目。
- 2. 在代码和文本编辑器窗口中显示 Pass.cs 文件。
- 3. 编辑 Value 方法，使其将参数作为 ref 参数接受。

Value 方法应如下所示：

```
class Pass
{
    public static void Value(ref int param)
    {
        param = 42;
    }
    ...
}
```

- 4. 在代码和文本编辑器窗口中显示 Program.cs 文件。
- 5. 取消前四条语句的注释。编辑 DoWork 方法的第三条语句，使 Pass.Value 方法调用将其参数作为 ref 参数传递。

> 注意 保留创建和测试 WrappedInt 对象的四条语句不变。

DoWork 方法现在应如下所示：

```
class Application
{
    static void DoWork()
    {
        int i = 0;
        Console.WriteLine(i);
        Pass.Value(ref i);
        Console.WriteLine(i);
        ...
    }
}
```

- 6. 在“调试”菜单上，单击“启动但不调试”以生成并运行程序。

这次，写入控制台窗口的前两个值是 0 和 42。此结果表明对 Pass.Value 方法的调用已成功修改了参数 i。

- 7. 按 Enter 键关闭应用程序并返回到 Visual Studio 2010。

> 注意 你可以在引用类型参数和值类型参数上使用 ref 和 out 修饰符。效果完全相同。参数成为参数的别名。如果将参数重新赋值给新构造的对象，则也会实际将参数重新赋值给新构造的对象。

## 计算机内存的组织方式

计算机使用内存来保存正在执行的程序以及这些程序使用的数据。要了解值类型和引用类型之间的差异，了解数据在内存中的组织方式很有帮助。

