

> 注意 有些情况下，结构体会在堆上而非栈上创建。这种情况最常见于类声明的字段为结构体类型时。当创建此类类的对象时，结构体的内存作为对象的一部分在堆上分配，而不是单独在栈上分配。

类与结构体在继承方面还有其他差异。这些差异在第 12 章“使用继承”中介绍。

## 声明结构体变量

定义结构体类型后，可以像使用其他任何类型一样使用它。例如，如果已定义 Time 结构体，则可以创建 Time 类型的变量、字段和参数，如本示例所示：

```
struct Time
{
    private int hours, minutes, seconds;
    ...
}

class Example
{
    private Time currentTime;

    public void Method(Time parameter)
    {
        Time localVariable;
        ...
    }
}
```

> 注意 与枚举一样，可以使用 ? 修饰符创建结构体变量的可空版本。然后可以将 null 值赋给该变量，如下所示：

```
Time? currentTime = null;
```

## 了解结构体初始化

本章前面介绍了如何使用构造函数初始化结构体中的字段。如果调用构造函数，前面描述的各项规则可保证结构体中的所有字段都已初始化：

```
var now = new Time();
```

下图描绘了此结构体中字段的状态：

![](img/9e8943a8ec32fe260d556824a524bdf0_270_0.png)

但是，由于结构体是值类型，也可以不调用构造函数创建结构体变量，如下示例所示：

```
Time now;
```

这次，变量已创建，但其字段保持未初始化状态。下图描绘了 now 变量中字段的状态。任何尝试读取结构体或访问这些字段中值的操作都会导致编译器错误“Use of unassigned local variable。”

![](img/9e8943a8ec32fe260d556824a524bdf0_270_1.png)

> 在两种情况下，now 变量都在栈上创建。

如果编写了自己的结构体构造函数，也可以使用它来初始化结构体变量。如前面在本章中所述，结构体构造函数必须始终显式初始化其所有字段。例如：

```
struct Time
{
    private int hours, minutes, seconds;
    ...
    public Time(int hh, int mm)
    {
        hours = hh;
        minutes = mm;
        seconds = 0;
    }
}
```

下示例通过调用用户定义的构造函数来初始化 now：

```
Time now = new Time(12, 30);
```

![](img/9e8943a8ec32fe260d556824a524bdf0_271_0.png)

是时候将这些知识付诸实践了。在下面的练习中，你将创建并使用一个结构体来表示日期。

## 创建和使用结构体类型

- 1. 在 StructsAndEnums 项目中，在“代码和文本编辑器”窗口中显示 Date.cs 文件。
- 2. 将 StructsAndEnums 命名空间内的 // TODO: 注释替换为名为 Date 的结构体。

此结构体应包含三个私有字段：一个名为 year 且类型为 int 的字段，一个名为 month 且类型为 Month 的字段（使用前面练习中创建的枚举），以及一个名为 day 且类型为 int 的字段。Date 结构体应完全如下所示：

```
struct Date
{
    private int year;
    private Month month;
    private int day;
}
```

考虑编译器将为 Date 生成的默认构造函数。此构造函数将 year 设置为 0，将 month 设置为 0（1 月的值），将 day 设置为 0。年份值 0 无效（因为不存在公元 0 年），日值 0 也无效（因为每个月从第 1 天开始）。解决此问题的一种方法是通过实现 Date 结构体来转换年份和日值，使得当 year 字段持有值 Y 时，该值表示年份 Y + 1900（如果你愿意，可以选择不同的世纪，但我生命中大多数重要事件都发生在上个世纪），而当 day 字段持有值 D 时，该值表示日期 D + 1。然后，默认构造函数将把三个字段设置为表示日期 1900 年 1 月 1 日的值。

如果可以重写默认构造函数并编写自己的构造函数，这将不是问题，因为你可以直接将 year 和 day 字段初始化为有效值。但是，你无法这样做，因此必须在结构体中实现逻辑，将编译器生成的默认值转换为问题域中有意义的值。

虽然无法重写默认构造函数，但定义非默认构造函数仍然是良好做法，以允许用户显式将结构体中的字段初始化为有意义的非默认值。

- 3. 向 Date 结构体添加一个公共构造函数。此构造函数应接受三个参数：一个名为 ccyy 的 int 用于年份，一个名为 mm 的 Month 用于月份，以及一个名为 dd 的 int 用于日期。使用这三个参数初始化相应的字段。值为 Y 的 year 字段表示年份 Y + 1900，因此必须将 year 字段初始化为 ccyy - 1900。值为 D 的 day 字段表示日期 D + 1，因此需要将 day 字段初始化为 dd - 1。

Date 结构体现在应如下所示（构造函数以粗体显示）：

```
struct Date
{
    private int year;
    private Month month;
    private int day;

    public Date(int ccyy, Month mm, int dd)
    {
        this.year = ccyy - 1900;
        this.month = mm;
        this.day = dd - 1;
    }
}
```

- 4. 在构造函数之后向 Date 结构体添加一个名为 ToString 的公共方法。此方法不接受参数，并返回日期的字符串表示形式。请记住，year 字段的值表示年份 + 1900，day 字段的值表示日期 + 1。

> 注意 ToString 方法与你迄今所见的方法略有不同。每种类型（包括你定义的结构体和类）都会自动拥有一个 ToString 方法，无论你是否需要。其默认行为是将变量中的数据转换为该数据的字符串表示形式。有时默认行为有意义，有时则不然。例如，为 Date 结构体生成的 ToString 方法的默认行为仅生成字符串 StructsAndEnums.Date。引用 Douglas Adams 所著《The Restaurant at the End of the Universe》（Pan Macmillan, 1980）中 Zaphod Beeblebrox 的话，这是“精明，但乏味”。你需要使用 override 关键字定义此方法的新版本，以重写默认行为。重写方法的主题将在第 12 章中更详细地讨论。

ToString 方法应如下所示：

```
struct Date
{
    ...

    public override string ToString()
    {
        string data = $"{this.month} {this.day + 1} {this.year + 1900}";
        return data;
    }
}
```

在此方法中，你将使用 month 字段值的文本表示形式、表达式 this.day + 1 和表达式 this.year + 1900 构建格式化字符串。ToString 方法将格式化字符串作为其结果返回。

- 5. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。
- 6. 在 doWork 方法中，注释掉四条现有语句。
- 7. 向 doWork 方法添加语句，声明名为 defaultDate 的局部变量，并使用默认 Date 构造函数将其初始化为 Date 值。再向 doWork 添加一条语句，通过调用 Console.WriteLine 在控制台上显示 defaultDate 变量。

![](img/9e8943a8ec32fe260d556824a524bdf0_273_0.png)

> 注意 Console.WriteLine 方法会自动调用其参数的 ToString 方法，以将参数格式化为字符串。

doWork 方法现在应如下所示：

```
static void doWork()
{
    ...
    var defaultDate = new Date();
    Console.WriteLine(defaultDate);
}
```

![](img/9e8943a8ec32fe260d556824a524bdf0_273_1.png)

> 注意 当你键入 new Date( 时，IntelliSense 会自动检测到 Date 类型有两个可用构造函数。

- 8. 在“调试”菜单上，选择“启动但不调试”以生成并运行程序。验证日期 1900 年 1 月 1 日是否写入控制台。
- 9. 按 Enter 键返回到 Visual Studio 2022 编程环境。
- 10. 在“代码和文本编辑器”窗口中，返回到 doWork 方法并添加两条更多语句。在第一条语句中，声明名为 weddingAnniversary 的局部变量，并将其初始化为 2021 年 7 月 4 日。（我确实在美国独立日结婚，尽管那是很多年前在英国发生的。）在第二条语句中，将 weddingAnniversary 的值写入控制台。

doWork 方法现在应如下所示：

```
static void doWork()
{
    ...
    Date weddingAnniversary = new Date(2021, Month.July, 4);
    Console.WriteLine(weddingAnniversary);
}
```

