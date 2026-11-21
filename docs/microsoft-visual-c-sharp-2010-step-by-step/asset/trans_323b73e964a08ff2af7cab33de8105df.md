

这两条语句声明了两个名为 leftHandSide 和 rightHandSide 的 int 变量。然而，有趣的部分在于变量的初始化方式。在这两种情况下，都会调用 System.Int32 类的 Parse 方法。（System 是一个命名空间，Int32 是该命名空间中的类名。）你以前见过这个方法；它接受一个字符串参数并将其转换为 int 值。这两行代码会获取用户在窗体上的 lhsOperand 和 rhsOperand 文本框控件中输入的任何内容，并将其转换为 int 值。

- 4. 查看 calculatedClick 方法中的第四条语句（在 if 语句和另一个左花括号之后）：

```
calculatedValue = addValues(leftHandSide, rightHandSide);
```

这条语句调用 addValues 方法，将 leftHandSide 和 rightHandSide 变量的值作为参数传递。addValues 方法返回的值存储在 calculatedValue 变量中。

- 5. 查看下一条语句：

```
showResult(calculatedValue);
```

这条语句调用 showResult 方法，将 calculatedValue 变量中的值作为参数传递。showResult 方法不返回值。

- 6. 在“代码和文本编辑器”窗口中，找到你之前查看过的 showResult 方法。该方法的唯一语句如下：

```
result.Text = answer.ToString();
```

请注意，ToString 方法调用使用了括号，即使没有参数。

> 提示 你可以通过在方法名前加上对象名称来调用属于其他对象的方法。在前面的示例中，表达式 answer.ToString() 调用属于名为 answer 的对象的名为 ToString 的方法。

## 应用作用域

在一些示例中，你可以看到可以在方法内创建变量。这些变量在定义处开始存在，同一方法中的后续语句随后可以使用这些变量；变量只能在创建后才能使用。当方法结束时，这些变量会消失。

如果变量可以在程序的特定位置使用，则该变量在该位置处于作用域内。换句话说，变量的作用域仅仅是该变量可用的程序区域。作用域既适用于方法，也适用于变量。标识符（变量或方法）的作用域与引入该标识符的声明在程序中的位置相关联，你将在后面了解这一点。

## 定义局部作用域

构成方法体的左花括号和右花括号定义了一个作用域。你在方法体内声明的任何变量都属于该方法的作用域；当方法结束时，这些变量会消失，并且只能由在该方法中运行的代码访问。这些变量称为局部变量，因为它们局限于声明它们的方法；它们不在任何其他方法的作用域内。这种安排意味着你不能使用局部变量在方法之间共享信息。请看这个示例：

```
class Example
{
    void firstMethod()
    {
        int myVar;
        ...
    }
    void anotherMethod()
    {
        myVar = 42; // error - variable not in scope
        ...
    }
}
```

此代码无法编译，因为 anotherMethod 正在尝试使用不在作用域内的变量 myVar。变量 myVar 仅可用于 firstMethod 中且出现在声明 myVar 的代码行之后的语句。

## 定义类作用域

构成类体的左花括号和右花括号也会创建一个作用域。你在类体内（但不在方法内）声明的任何变量都属于该类的作用域。类定义的变量的正确 C# 名称是字段。与局部变量不同，你可以使用字段在方法之间共享信息。请看这个示例：

```
class Example
{
    void firstMethod()
    {
        myField = 42; // ok
        ...
    }
}
```

```
void anotherMethod()
{
    myField++; // ok
    ...
}
int myField = 0;
}
```

变量 myField 在类中定义，但在方法 firstMethod 和 anotherMethod 之外。因此，myField 具有类作用域，可供类中所有方法使用。

关于这个示例还有一点需要注意。在方法中，必须先声明变量才能使用它。字段则略有不同。方法可以在定义字段的语句之前使用该字段——编译器会为你处理这些细节！

## 重载方法

如果两个标识符名称相同且在同一作用域中声明，则它们被重载。通常，重载的标识符是一个会被捕获为编译时错误的 bug。例如，如果在同一方法中声明两个同名的局部变量，编译器会报告错误。同样，如果在同一个类中声明两个同名的字段或两个相同的方法，也会得到编译时错误。考虑到到目前为止的所有内容都证明是编译时错误，这个事实似乎不值得一提。但是，有一种方法可以重载标识符，而这种方法既有用又重要。

请考虑 Console 类的 WriteLine 方法。你已经使用此方法将字符串写入屏幕。但是，在编写 C# 代码时在“代码和文本编辑器”窗口中键入 WriteLine 时，你会注意到 Microsoft IntelliSense 会给出 19 个不同的选项！WriteLine 方法的每个版本都采用不同的参数集；一个版本不采用参数并仅输出一个空行，另一个版本采用 bool 参数并输出其值的字符串表示形式（True 或 False），另一个实现采用 decimal 参数并将其作为字符串输出，依此类推。在编译时，编译器会查看你传入的参数的类型，然后调用具有匹配参数集的方法版本。请看这个示例：

```
static void Main()
{
    Console.WriteLine("The answer is ");
    Console.WriteLine(42);
}
```

重载主要在需要对不同数据类型执行相同操作时很有用。当不同的实现具有不同的参数集时，你可以重载方法；也就是说，它们名称相同但参数数量不同，或参数类型不同。允许此功能是为了在调用方法时，你可以提供一个逗号分隔的参数列表，编译器使用参数的数量和类型来选择其中一个重载方法。但是，请注意，虽然你可以重载方法的参数，但不能重载方法的返回类型。换句话说，你不能声明两个名称相同且仅在返回类型上不同的方法。（编译器很聪明，但也没那么聪明。）

## 编写方法

在以下练习中，你将创建一个方法，用于计算顾问按固定日费率在给定的咨询天数内应收取的费用。你将先开发应用程序的逻辑，然后使用“生成方法存根向导”来帮助你编写此逻辑使用的方法。接下来，你将在控制台应用程序中运行这些方法以了解程序。最后，你将使用 Visual Studio 2010 调试器在方法调用运行时逐过程进入和退出。

## 开发应用程序的逻辑

- 1. 使用 Visual Studio 2010，打开“文档”文件夹中 \\Microsoft Press\\Visual CSharp Step By Step\\Chapter 3\\DailyRate 文件夹下的 DailyRate 项目。

- 2. 在“解决方案资源管理器”中，双击文件 Program.cs 以在“代码和文本编辑器”窗口中显示程序的代码。

- 3. 将以下语句添加到 run 方法体中，位于左花括号和右花括号之间：

```
double dailyRate = readDouble("Enter your daily rate: ");
int noOfDays = readInt("Enter the number of days: ");
writeFee(calculateFee(dailyRate, noOfDays));
```

当应用程序启动时，run 方法由 Main 方法调用。（调用它的方式需要了解类，我们将在第 7 章“创建和管理类和对象”中介绍。）

你刚刚添加到 run 方法的代码块会调用 readDouble 方法（你将很快编写该方法）以询问用户顾问的日费率。下一条语句调用 readInt 方法（你也将编写该方法）以获取天数。最后，调用 writeFee 方法（待编写）以在屏幕上显示结果。请注意，传递给 writeFee 的值是 calculateFee 方法（你需要编写的最后一个方法）返回的值，该方法采用日费率和天数并计算应支付的总费用。

