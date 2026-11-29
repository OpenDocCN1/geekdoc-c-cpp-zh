

```
Controls->Add(editCommand);
}
```

清单 14-2 中的代码首先创建一些基本控件。请注意，确定按钮具有常规事件处理程序（你可以在源代码光盘的 \Chapter 14\CommandLine 文件夹中找到代码）。值得注意的是，将按钮放置在窗体上所使用的技术。在许多情况下，你需要使用诸如清单 14-2 中所示的控件放置技术，因为 Visual C++ .NET 缺乏设计器支持。

第一个文本框包含用于启动应用程序的显示方法。在某些情况下，你可能选择在应用程序中捕获此信息，以便可以替代默认设置。例如，你可能不希望允许用户以最大化方式启动应用程序。在此示例中，我们只是在屏幕上显示显示方法。请注意，某些显示方法使用不同的常量，但最终执行相同的操作。例如，SW_SHOWMAXIMIZED 和 SW_MAXIMIZE 本质上是相同的值，因此你只需检查其中一个即可。

第二个文本框稍微复杂一些。我们需要解析命令行，然后显示各个元素。这意味着创建一个多行控件。请注意，代码还启用了滚动条的使用，以确保用户可以查看文本框中长命令行条目的所有内容。

> **提示**
> 
> 你可能会好奇，为什么我没有为文本框使用 **AppendText()** 方法，而是使用清单 14-2 中所示的连接字符串的复杂技术。事实是，此方法在某些地方工作正常，但在此处不行。尽管理论上你应该使用 **AppendText()** 来减少代码量，但 **AppendText()** 方法始终会显示异常消息。Microsoft 目前正在修复此问题。

解析命令行相对容易。示例首先使用 **Split()** 方法创建单个字符串的数组。请注意 Separator 变量的用法，它包含一个单一值——在此例中为空格。但是，**Split()** 方法确实允许你基于其他分隔符字符拆分字符串。这是 .NET 带到开发环境中更通用的增强功能之一。一个 **for** 循环将各个命令行条目与换行符组合，因此它们显示在单独的行上。以下是使用调试器运行应用程序并使用默认命令行条目“One Two Three Four”时你将看到的内容。

![](img/b4bb46e2ff9c96ab56b7a71c2e2aa85e_374_0.png)

此时，你可能会好奇如何在调试器中提供命令行参数。在类视图中右键单击 CommandLine，然后从上下文菜单中选择“属性”。选择“调试”文件夹，你将看到调试条目列表，包括接下来显示的“命令参数”条目。

![](img/b4bb46e2ff9c96ab56b7a71c2e2aa85e_374_1.png)

## 使用委托

委托是 .NET 的新事件类。使用委托与使用事件有些不同，因为委托需要一种特殊的编码技术。在某些方面，使用委托比使用事件提供更大的灵活性。例如，委托可以满足多个处理程序的需求，并且如果需要，委托可以以独特的方式满足这些需求。但是，考虑到委托和事件之间的差异，大多数经验丰富的程序员认为它们至少是令人困惑的。

**注意** 本节中的示例需要为窗体和其他功能编写大量代码。清单仅显示创建委托所需的基本代码，因此你需要查看磁盘上的源代码以了解如何创建控件。本节的源代码出现在源代码光盘的 \Chapter 14\Delegate 文件夹中。

委托可以采用多种形式，本节将讨论其中最容易理解的一种。此外，委托通常支持多个处理程序。本节将介绍两种处理程序形式，但我们将分别讨论它们。在多个处理程序场景中，委托实际上接收一个处理程序链表，并按顺序调用它们。

创建委托的第一步是声明委托必须采用的形式。__delegate 关键字创建一种特殊的类，使你能够定义委托原型。以下是声明委托时通常使用的代码：

```
// Create the delegate.
public __delegate void DisplayMessage(String *Subject, String *Title);
```

如你所见，代码相对简单。请注意，委托依赖于 __delegate 关键字，而不是本书中大多数类用来指示托管状态的 __gc。你定义返回值（通常为 Void）、委托名称以及委托需要的任何参数。重要的是要注意，这一行代码代表一个完整的类。Visual C++ 在幕后为你创建该类。因此，委托定义通常出现在命名空间内，但在类之外。

**注意** 单播委托可以有返回值。虽然多播委托可以有返回值，但提供返回值没有意义，因为每个客户端都期望不同的返回值。此外，委托无法预料客户端的要求。

委托需要一个外部实体来存储要处理的数据和委托的处理程序列表。这些实体通常出现在单独的类中。该类可以提供从数据库操作这样复杂的功能，到管理内存中列表这样简单的功能。话虽如此，你可以一次跟踪一个数据成员，但该技术无法充分展示委托的强大功能。清单 14-3 显示了示例的 ProcessMessageClass。

### 清单 14-3

```
public __gc class ProcessMessageClass
{
private:
// Using this struct makes it easier to store the
// Subject and Title values.
__gc struct Message
{
public:
String *Subject;
String *Title;
Message(String *_Subject, String *_Title)
{
Subject = _Subject;
Title = _Title;
}
};

// Create an array to hold the message values.
ArrayList *Msg;

public:
// Add an event recipient.
void add_Message(String* Subject, String* Title);

// Fire the event.
void ProcessMessage(DisplayMessage *Del);
};

void ProcessMessageClass::add_Message(String* Subject, String*
Title)
{
    if (!Msg)
    Msg = new ArrayList ();

    Msg->Add(new Message(Subject, Title));
}

void ProcessMessageClass::ProcessMessage(DisplayMessage *Del)
{
    Message* Current;
    int     Counter;

    // Process each message in the message list.
    if (Msg)
    {
        for (Counter = 0; Counter < Msg->Count; Counter++)
        {
            //Current = (Message*)Msg->get_Item(Counter);
            Current = __try_cast<Message*>(Msg->get_Item(Counter));
            Del(Current->Subject, Current->Title);
        }
    }
}
```

如你所见，示例使用名为 Message 的结构来存储暴露给处理程序的数据元素。请注意，Message 作为 ProcessMessageClass 中的子类出现。任何结构都必须以 __gc 属性开头，就像类一样。示例将存储消息主题（内容）和标题。ArrayList 数据成员 Msg 是示例的内存数据库。它保存代码添加到用户希望处理的消息列表中的每一项。数据库的最后一部分是 add_Message()。此方法将新消息添加到 Msg。请注意，该方法还验证 Msg 在开始使用之前是否已实例化。你无法在方法调用之外实例化 Msg，因此这段额外代码始终是必要的。

**提示** 你必须将 System::Collections 命名空间添加到项目中才能使用 ArrayList 数据类型。ArrayList 数据类型为创建应用程序的内存数据库提供了一种极其灵活的方法。当然，你需要为任何永久数据提供磁盘存储。

**ProcessMessage()** 是委托处理机制的活跃部分。它接收我们之前讨论的委托的实现（处理程序），并将 Msg 中的数据发送给处理程序进行处理。**ProcessMessage()** 开始时不知道它会接收一个还是多个处理程序，也不关心哪个处理程序处理数据。简而言之，它在代码创建所需连接之前，与应用程序的客户端部分完全断开连接。

请注意 **ProcessMessage()** 如何处理数据请求。首先，你必须确保 Msg 包含要处理的数据（否则，你会收到 Null 引用错误）。Msg 中存储的数据是对象格式。__try_cast 关键字使代码能够将对象转换为 Message 指针。你仍然可以使用 C 风格的强制转换，如注释代码所示，但在托管环境中，Visual C++ .NET 会以警告标记该条目。

让我们讨论向数据库添加条目的过程。测试窗体包含两个文本框，用于告诉应用程序要存储哪些数据以便稍后显示。你还必须创建并实例化一个 ProcessMessageClass 对象。示例使用 MyMsg 作为对象名称。以下代码显示了应用程序如何将两个文本框中包含的信息发送到数据库进行处理。

```
void DelegateTest::AddMessage_Click(Object * sender, EventArgs* e)
{
 // Add new messages to the message list.
 MyMsg->add_Message(txtSubject->Text, txtTitle->Text);
}
```

首先，我们需要创建数据处理类 ProcessMessageClass 的实例。每当用户单击“添加”时，应用程序都会使用两个文本框中的值调用 add_Message()。add_Message() 方法将这些条目添加到 ArrayList Msg。

此时，我们有了委托、数据库以及将数据交给处理的方法。接下来是处理程序。处理程序是我们之前讨论的委托的实现。清单 14-4 中的代码表明，重要的是处理程序的形式，而不是内部代码。

### 清单 14-4

```
// Create a dialog-based message handler.
void DelegateTest::PrintMessage(String *Subject, String *Title)
{

