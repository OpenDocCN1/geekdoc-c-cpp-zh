

条件，这些条件允许由执行模型程序的工具或模型程序运行的环境在运行时选择方法调用的顺序。

### 5.3.4 Select the actions

通常先选择操作往往更容易，因为我们可以通过简单地观察行为来识别它们。请记住，我们选择了高级别的行为抽象，其中每个操作都是选择一个会导致新屏幕出现的选项。我们选择这些操作：

SelectMessages 和 SelectTopics 操作选择那些页面；这些操作分别在用户单击主题标题或组名称时发生。ShowTitles 和 ShowText 显示主题页面上显示的详细信息。SortByFirst 和 SortByMostRecent 在仅显示标题时选择主题页面的排序顺序。

操作的名称称为操作符号。模型程序使用的所有操作符号的集合称为其操作词汇表或简称词汇表。

### 5.3.5 Write sample traces

既然我们已经识别了操作，就可以描述行为了。根据我们对系统应如何行为的观察和理解，我们写下一些系统可以执行且模型程序也必须能够执行的跟踪。每个跟踪只是我们识别的词汇表中（部分）操作的序列。以下是一个示例跟踪：

```
ShowTitles(); SortByFirst(); SortByMostRecent(); ShowText();
```

并非所有序列都是允许的，因为并非所有操作在每个状态中都可用或启用。写下一些模型程序不应该能够执行的跟踪也很有用。例如：

```
ShowTitles(); SortByFirst(); SortByFirst(); ShowText();
```

系统无法执行此跟踪，因为有两个连续的 SortByFirst 操作。在第一个之后，此操作不再启用。

在继续初步分析然后编码模型程序时，参考这些示例跟踪很有帮助。在此阶段，制作一个总结许多跟踪的表格或图表也很有帮助，如第 6 章所示。

### 5.3.6 Select the state variables

现在我们可以选择状态变量了。这有点更困难，因为我们不能简单地观察它们。我们必须从行为中推断它们；特别是，从我们写下的示例跟踪中推断。（在此示例中，我们无法访问任何源代码或文档。）

模型程序中的状态变量仅服务于三个目的：首先，通过选择每个状态中启用的操作来确定哪些运行是可能的；其次，通过存储操作的参数和返回值来确定运行期间出现的数据；第三，通过描述安全状态和接受状态来支持安全性和活性分析。

我们选择这些状态变量：`page` 变量指示显示哪种页面，`Topics` 或 `Messages`。`style` 变量指示主题页面上条目的外观。`WithText` 或 `TitlesOnly`。`sort` 变量指示仅显示标题时主题页面的排序顺序：`ByFirst` 或 `ByMostRecent`。

决定操作排序的存储信息称为 `control state`；其他存储信息是 `data state`。我们所有的状态变量都存储 `control state`。在此示例中，我们选择了高级别的数据抽象，忽略页面内容（标题和消息）。我们的操作没有参数或返回值。因此，此模型程序没有数据状态，除了控制状态中已存储的内容之外。

通过将状态变量限制为控制状态，我们确保模型程序是有限的。事实上，它相当小。程序的 `state space` 是它可以到达的所有状态的集合。这里我们只有三个状态变量，每个只有两个值，因此该程序的状态空间中最多可以有 2 x 2 x 2 或八个状态。实现的状态空间是“无限”的，因为它包括主题和消息，这些包括字符串，一种具有“无限”数量值的数据类型。我们对状态变量的选择有限化了模型程序。这是数据抽象的一个示例。

## 5.4 Coding the model program

既然我们已经选择了操作和状态变量，就可以编码模型程序了（图 5.4 和 5.5）。建模库和工具支持以几种特定样式编码的程序。为了与工具配合使用，模型程序必须以其中一种样式编码。在本章中，我们介绍本书中大多数示例所使用的样式。以这种样式编写模型程序的完整参考出现在附录 A 中。其他样式在第 7 章第 7.3.2 节中介绍。

```
using NModel;
using NModel.Attributes;
using NModel.Execution;

namespace NewsReader
{
    static class NewsReaderUI
    {
        // Types for each state variable
        enum Page { Topics, Messages };
        enum Style { WithText, TitlesOnly };
        enum Sort { ByFirst, ByMostRecent };

        // State variables, initial state
        static Page page = Page.Topics;
        static Style style = Style.WithText;
        static Sort sort = Sort.ByMostRecent;

        // Actions: enabling condition, then action method
        static bool SelectMessagesEnabled()
        {
            return (page == Page.Topics);
        }

        [Action]
        static void SelectMessages()
        {
            page = Page.Messages;
        }

        static bool SelectTopicsEnabled()
        {
            return (page == Page.Messages);
        }

        [Action]
        static void SelectTopics()
        {
            page = Page.Topics;
        }

        // to be continued ...
    }
}
```

图 5.4. 基于 Web 的新闻阅读器：模型程序（第 1 部分）。

```
static bool ShowTitlesEnabled()
{
    return (page == Page.Topics && style == Style.WithText);
}

[Action]
static void ShowTitles()
{
    style = Style.TitlesOnly;
}

static bool ShowTextEnabled()
{
    return (page == Page.Topics && style == Style.TitlesOnly);
}

[Action]
static void ShowText()
{
    style = Style.WithText;
}

static bool SortByFirstEnabled()
{
    return (page == Page.Topics && style == Style.TitlesOnly
        && sort == Sort.ByMostRecent);
}

[Action]
static void SortByFirst()
{
    sort = Sort.ByFirst;
}

static bool SortByMostRecentEnabled()
{
    return (page == Page.Topics && style == Style.TitlesOnly
        && sort == Sort.ByFirst);
}

[Action]
static void SortByMostRecent()
{
    sort = Sort.ByMostRecent;
}
}
}
```

图 5.5. 基于 Web 的新闻阅读器：模型程序（第 2 部分）。

### 5.4.1 Program structure

模型程序必须包含 `using` 语句以使用建模库 `NModel.dll` 的命名空间。典型的模型程序使用 `NModel`、`NModel.Attributes` 和 `NModel.Execution` 命名空间。所有这些都由库 `NModel.dll` 提供。模型程序被编译为库，例如，通过类似这样的命令（其中 `DEVPATH` 是存储包含库的目录路径的环境变量，例如 `C:\Program Files\NModel\bin`）：

```
csc /t:library /r:"%DEVPATH%\NModel.dll" NewsReaderUI.cs
```

我们为每个模型程序在其自己的命名空间中编码。模型程序由其命名空间中声明的类型定义的操作和变量组成。命名空间名称是模型程序名称：本示例中的 `NewsReader`。模型程序可以包含多个类（或其他类型）；这个简单的示例只有一个类。

`NewsReader` 声明一些变量来存储状态，一些方法来实现操作，以及一些方法来测试每个操作何时启用。这就是模型程序的全部内容。模型程序没有 main 方法或任何其他用于调用操作的控制结构。

我们建议不带访问修饰符地编码模型程序，因此大多数类型和成员都具有默认的私有访问权限。工具可以访问私有类型和成员（使用我们将在第 6 章中描述的机制）。

### 5.4.2 State variables

模型程序的状态变量是在模型程序命名空间中声明的静态字段和实例字段。包括公共和非公共字段。包括从基类（模型命名空间之外）继承的字段。

在我们的示例中，只有三个状态变量。每个只有少数几个值，因此我们为每个声明一个枚举类型。

```
enum Page { Topics, Messages };
enum Style { WithText, TitlesOnly };
enum Sort { ByFirst, ByMostRecent };
```

在我们的示例中，所有状态变量都是静态变量。我们声明所有三个，并在声明中分配初始状态。

```
static Page page = Page.Topics;
static Style style = Style.WithText;
static Sort sort = Sort.ByMostRecent;
```

