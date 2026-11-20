

看看正下方，你会找到一行包含语句 `void Start();`；该语句创建一个作为 Example 类成员的函数。要创建此类的实例，我们将 `MyNewClass mClass = new MyNewClass();` 添加到 `Start();` 函数中。

![](img/c2d973d966e3bd0374c67db0671bafd0_142_0.png)

让我们来看看前两个单词，或者说是标记。第一个标记 MyNewClass 指示我们打算创建的对象类型。我们创建的类现在是一种新的数据类型。一旦 MyNewClass 被声明为类，它就成为创建一种由其标识符标识的新数据类型的指令。
我们知道变量是通过关键字后跟标识符来声明的，例如 int i；类变量的声明方式类似：MyNewClass mClass。但是，与 int 不同，类不能被赋予普通数据。

区分 int 和类的在于类型的创建和赋值方式。我们稍后会详细讨论，届时我们会对数据类型有更深入的理解，但目前，我们将 int 视为基本类型。

在实践中，你创建的几乎每个新行为都将以一个新类开始。在项目开始时，你可能会为每个游戏物品、角色、效果等创建唯一的类。这并不意味着你会为相似的物品创建不同的类。例如，蓝色钥匙和红色钥匙可能以类似的方式工作，它们之间唯一的区别是颜色。在这种情况下，你的类可以包含任何所需颜色的选项。

## 4.4.1.2 值类型和引用类型

虽然我们声明了 class MyNewClass，但还没有给它任何要做的事情。目前，MyNewClass 中没有任何内容。一旦我们开始向 MyNewClass 添加功能，给类赋值的任务就会变得模糊。例如：

```
MyNewClass newClass = 1;
```

![](img/c2d973d966e3bd0374c67db0671bafd0_142_1.png)

如果 MyNewClass 是一个僵尸，那这意味着什么？1 是他的名字吗？他有多少生命值？或者他的护甲值是多少？因为 C# 无法确定，计算机无法猜测。
这区分了像 int 这样的值类型和像 MyClass 这样的引用类型。但是，在进入关于类型的章节之前，我们需要更多地了解类，所以我们回到当前主题。
因此，在创建引用类型的新实例时，我们需要使用 new MyNewClass(); 形式来分配 MyNewClass 类型的变量。因此，MyNewClass newClass = new MyNewClass(); 用于为 MyNewClass 创建变量，并将变量 newClass 分配给正确类的新实例。

为了说明清楚，int i 的赋值方式与我们给 newClass 赋值完全相同。

```
int i = new System.Int32();
```

如果我们希望 int 声明看起来与类声明相同，可以使用上述语句。这不合常规且没有必要，但是可行的。重要的是要知道这样的事情确实存在，并且 C# 足够灵活，允许我们这样做。

## 4.4.2 添加数据字段

数据字段是类内部的任何类型的信息。我们将在第 6.5.3 节中介绍数据类型的真正含义，但目前我们假设数据可以是几乎任何东西，包括数字。当类添加了数据字段时，我们为类提供了一个保存信息的地方，并允许类记住或存储一些数据。例如，如果我们要为游戏编写一个僵尸，我们需要僵尸知道或存储它吃了多少个大脑，或者它被玩家击中了多少次。

```
class DataFields
{
    int myNumber;
}
```

要向 DataFields 类添加数据字段，我们使用与任何其他变量相同的声明。这应该很明显，但由于我们在类中编写类，这可能有点令人困惑。但是，当它声明为 int myNumber; 时，我们暂时不允许使用它。

## 4.4.3 访问修饰符和点运算符

要查看类的成员，我们使用点运算符 (.) 来告诉 C# 我们想要访问类的成员。当向类添加新数据字段时，会为其分配类型和标识符。标识符变成了我们在点之后用来请求访问该数据或函数的单词。

```
class DataFields
{
    int myNumber;
}
```

```
void TestAccess()
{
    DataFields data = new DataFields();
    data.
```

![](img/c2d973d966e3bd0374c67db0671bafd0_143_0.png)

如果我们在使用 Visual Studio 时尝试查找 myNumber 数据字段，我们不会在成员列表中看到 myNumber 数据字段。要使 int myNumber 可访问，我们需要 public 关键字。public 关键字与其他几个更改类中变量可访问性的关键字类似；这样的关键字称为访问修饰符。我们将使用多个访问修饰符，但目前我们只需熟悉 public 访问修饰符。

在 int myNumber 之前添加 public 关键字会更改对 DataFields 外部类的可访问性，并允许其他对象看到该数据字段。以这种方式更改的数据字段称为实例变量，它们是类的每个实例所独有的。

实例是基于其创建所依据的类的唯一版本或对象。每个实例都作为从其依据的类创建的新对象独立存在。所有类成员对每个实例都是唯一的。有一些系统可以绕过这种行为，但我们将在第 5.5 节中讨论。

为了说明这一点，我们将创建该类的几个实例，并将数据字段设置为不同的值。

```
DataFields dataOne = new DataFields();
dataOne.myNumber = 1;
DataFields dataTwo = new DataFields();
dataTwo.myNumber = 7;
DataFields dataThree = new DataFields();
dataThree.myNumber = 11;
```

在这里，我们创建了三个 DataFields 实例。每个实例都有自己的 myNumber 数据字段，并且每个实例都可以被赋予唯一的值。为了验证这一点，我们使用 Unity Debug.Log 来打印每个 DataFields 实例的 myNumber 字段的值。

```
Debug.Log(dataOne.myNumber);
// 1
Debug.Log(dataTwo.myNumber);
// 7
Debug.Log(dataThree.myNumber);
// 11
```

在 dataThree.myNumber 赋值后添加这三行。我们可以通过向类中添加一个为我们执行此操作的函数来做一些有用的事情。类成员可以包含不止变量。作为成员的函数可以通过点运算符访问。

```
class DataFields
{
    public int myNumber;

    public void PrintMyNumber()
    {
        Debug.Log(myNumber);
    }
}
```

向 PrintMyNumber() 函数中添加一个使用 Debug.Log(myNumber); 打印的函数，以与 myNumber 相同的方式设为 public。我们将在第 5 章更详细地了解函数，但这个示例作为一个快速简便的介绍，我们仍会回到一个简单的函数。

PrintMyNumber 函数和 myNumber 字段都存在于 DataFields 类中并共享相同的作用域。点运算符仅在需要访问对象内部的成员时才需要。DataFields 的成员在类内部相互邻近。

```
DataFields firstData = new DataFields();
firstData.myNumber = 3;
firstData.PrintMyNumber();
// 3
```

上面示例中的 firstData 实例包含 myNumber 和 PrintMyNumber() 成员。要访问 firstData 内部的成员，你确实需要点运算符。点运算符允许你使用特定对象的特定成员。对象的每个实例都是唯一的。这允许你指定 DataFields 对象的每个唯一实例会发生什么。

## 4.4.4 类作用域

类的成员可以在类定义中以任何顺序出现。数据和函数的排列取决于风格和惯例。一种惯例可能是将数据字段与使用它们的函数放在一起。

```
class DataFunctionPairGrouping
{
    public int MyCounter;
    public void UseMyCounter()
    {
        MyCounter += 1;
        Debug.Log(MyCounter);
    }

    public float MyFloat;
    public void UseMyFloat()
    {
        MyFloat += 1.0f;
        Debug.Log(MyFloat);
    }
}

