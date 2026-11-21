

- 2. 在“代码和文本编辑器”窗口中显示 Util.cs 文件。

此文件在名为 Extensions 的命名空间中包含一个名为 Util 的静态类。除 // to do 注释外，该类为空。请记住，必须在静态类内定义扩展方法。

- 3. 向 Util 类添加一个名为 ConvertToBase 的公共静态方法。该方法应采用两个参数：一个名为 i 的 int 参数，前面加上 this 关键字以指示该方法是 int 类型的扩展方法，以及另一个名为 baseToConvertTo 的普通 int 参数。该方法应将 i 中的值转换为 baseToConvertTo 指示的进制。该方法应返回一个包含转换后值的 int。

ConvertToBase 方法应如下所示：

```
static class Util
{
    public static int ConvertToBase(this int i, int baseToConvertTo)
    {
    }
}
```

- 4. 向 ConvertToBase 方法添加一个 if 语句，用于检查 baseToConvertTo 参数的值是否在 2 到 10 之间。本练习使用的算法在此范围之外的值上不可靠。如果 baseToConvertTo 的值不在此范围内，请抛出带有合适消息的 ArgumentException。

ConvertToBase 方法应如下所示：

```
public static int ConvertToBase(this int i, int baseToConvertTo)
{
    if (baseToConvertTo < 2 || baseToConvertTo > 10)
        throw new ArgumentException("Value cannot be converted to base " +
            baseToConvertTo.ToString());
}
```

- 5. 将以下加粗的语句添加到 ConvertToBase 方法中，位于抛出 ArgumentException 的语句之后。此代码实现了一个众所周知的算法，用于将十进制数转换为不同的进制。（你在第 5 章“使用复合赋值和迭代语句”中见过将十进制数转换为八进制的此算法版本。）

```
public static int ConvertToBase(this int i, int baseToConvertTo)
{
    ...
    int result = 0;
    int iterations = 0;
    do
    {
        int nextDigit = i % baseToConvertTo;
        i /= baseToConvertTo;
        result += nextDigit * (int)Math.Pow(10, iterations);
        iterations++;
    }
    while (i != 0);

    return result;
}
```

- 6. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。

- 7. 在文件顶部的 using System; 语句之后添加以下 using 语句：

using Extensions;

此语句将包含 Util 类的命名空间带入作用域。如果不执行此任务，ConvertToBase 扩展方法将在 Program.cs 文件中不可见。

- 8. 向 Program 类的 DoWork 方法添加以下语句：

int x = 591;
for (int i = 2; i <= 10; i++)
{
    Console.WriteLine("0 in base {1} is {2}", x, i, x.ConvertToBase(i));
}

此代码创建一个名为 x 的 int 并将其设置为值 591。（你可以选择任何想要的整数值。）然后代码使用循环打印 591 在 2 到 10 之间的所有进制中的值。请注意，在 Console.WriteLine 语句中在 x 后键入句点 (.) 时，ConvertToBase 将显示为 IntelliSense 中的扩展方法。

- 9. 在“调试”菜单上，单击“启动但不调试”。确认程序向控制台显示显示 591 在不同进制中的值的消息，如下所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_280_0.png)

- 10. 按 Enter 关闭程序。

在本章中，你已了解如何使用继承定义类层次结构，现在应理解如何重写继承的方法并实现虚方法。你还了解了如何向现有类型添加扩展方法。

- 如果你想继续学习下一章
  保持 Visual Studio 2010 运行，并转到第 13 章。

- 如果你想现在退出 Visual Studio 2010
  在“文件”菜单上，单击“退出”。如果看到“保存”对话框，请单击“是”并保存项目。

## 第 12 章快速参考

| 要执行的操作 | 执行方法 |
|---|---|
| 从基类创建派生类 | 声明新类名，后跟冒号和基类名称。例如：
class Derived : Base
{
    ...
} |
| 作为继承类构造函数的一部分调用基类构造函数 | 在派生类构造函数体之前提供构造函数参数列表。例如：
class Derived : Base
{
    ...
    public Derived(int x) : Base(x)
    {
        ...
    }
    ...
} |
| 声明虚方法 | 声明方法时使用 virtual 关键字。例如：
class Mammal
{
    public virtual void Breathe()
    {
        ...
    }
    ...
} |
| 在派生类中实现重写继承虚方法的方法 | 在派生类中声明方法时使用 override 关键字。例如：
class Whale : Mammal
{
    public override void Breathe()
    {
        ...
    }
    ...
} |
| 为类型定义扩展方法 | 向静态类添加静态公共方法。第一个参数必须是正在扩展的类型，并前面加上 this 关键字。例如：
static class Util
{
    public static int Negate(this int i)
    {
        return -i;
    }
} |

## 第 13 章
创建接口和定义抽象类

完成本章后，你将能够：

- 定义指定方法签名和返回类型的接口。
- 在结构或类中实现接口。
- 通过接口引用类。
- 在抽象类中捕获常见实现细节。
- 实现不能用于派生新类的密封类。

从类继承是一种强大的机制，但继承的真正威力来自从接口继承。接口不包含任何代码或数据；它只是指定从接口继承的类必须提供的方法和属性。使用接口使你能够完全分离类的方法名称和签名与方法的实现。

抽象类在许多方面与接口相似，不同之处在于它们可以包含代码和数据。但是，你可以指定抽象类的某些方法是虚方法，以便从抽象类继承的类必须为这些方法提供自己的实现。你经常将抽象类与接口一起使用，它们共同提供了一种关键技术，使你能够构建可扩展的编程框架，你将在本章中发现这一点。

### 了解接口

假设你想定义一个新的集合类，使应用程序能够按集合所包含对象的类型决定的顺序存储对象。例如，如果集合包含字符串等字母数字对象，则集合应根据计算机的排序序列对对象进行排序；如果集合包含整数等数值对象，则集合应按数值对对象进行排序。

定义集合类时，你不希望限制其可以持有的对象类型（对象甚至可以是类或结构类型），因此你不知道如何对这些对象进行排序。问题是，如何在集合类中提供一个方法来对编写集合类时类型未知的对象进行排序？乍一看，此问题似乎与第 12 章“使用继承”中描述的 ToString 问题类似，可以通过声明集合类的子类可以重写的虚方法来解决。然而，情况并非如此。集合类与其持有的对象之间通常不存在任何继承关系，因此虚方法用处不大。稍加思考可知，问题在于集合中对象的排序方式取决于对象本身的类型，而不取决于集合。因此，解决方案是要求所有对象都提供一个类似于此处所示的 `CompareTo` 方法，以便集合可以调用该方法，从而比较这些对象：

```
int CompareTo(object obj)
{
    // return 0 if this instance is equal to obj
    // return < 0 if this instance is less than obj
    // return > 0 if this instance is greater than obj
    ...
}
```

集合类可以利用此方法对其包含的对象进行排序。

你可以为可收集对象定义一个包含 `CompareTo` 方法的接口，并指定集合类只能收集实现此接口的类。在这方面，接口类似于合同。如果类实现接口，则接口保证该类包含接口中指定的所有方法。此机制确保你能够在集合中的所有对象上调用 `CompareTo` 方法并对其进行排序。

接口使你能够真正将“什么”与“如何”分开。接口仅告诉你方法的名称、返回类型和参数。方法具体如何实现不是接口关心的问题。接口描述类应实现的功能，但不描述如何实现此功能。

### 定义接口

要定义接口，请使用 `interface` 关键字，而不是 `class` 或 `struct` 关键字。在接口内，声明方法与在类或结构中完全相同，只不过永远不指定访问修饰符（`public`、`private` 或 `protected`），并将方法体替换为分号。示例如下：

```
interface IComparable
{
    int CompareTo(object obj);
}
```

