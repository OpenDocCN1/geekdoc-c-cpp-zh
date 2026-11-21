

添加按钮和图标。表 10-1 总结了 MessageBox.Show() 方法 12 个版本中六个版本的功能。（其他六个版本对应表格中的条目，并附加了在希望 MessageBox 显示的组件前命名该组件。）当你使用 Show() 方法的任何版本时，必须按表格中列出的每个参数的正确顺序提供值。

| 传递给 MessageBox.Show() 的参数 | 说明 |
| :--- | :--- |
| string | 显示带有指定文本的消息框 |
| string, string | 显示带有指定文本和标题的消息框 |
| string, string, MessageBoxButtons | 显示带有指定文本、标题和按钮的消息框 |
| string, string, MessageBoxButtons, MessageBoxIcon | 显示带有指定文本、标题、按钮和图标的消息框 |
| string, string, MessageBoxButtons, MessageBoxIcon, MessageBoxDefaultButton | 显示带有指定文本、标题、按钮、图标和默认按钮的消息框 |
| string, string, MessageBoxButtons, MessageBoxIcon, MessageBoxDefaultButton, MessageBoxOptions | 显示带有指定文本、标题、按钮、图标、默认按钮和选项的消息框 |

表 10-1 与 MessageBox.Show() 方法一起使用的参数

例如，图 10-3 中的程序将两个字符串参数与 MessageBox.Show() 方法一起使用。图 10-4 显示了执行情况；请注意，程序中传递给 Show() 方法的第二个字符串参数出现在消息框的标题栏中。

```
using System;
using System.Windows.Forms;
public class MessageBox2
{
    public static void Main()
    {
        MessageBox.Show("Hello!", "MessageBox2");
    }
}
```

图 10-3 将两个字符串参数与 MessageBox.Show() 一起使用

![](img/eb7f478c8faf5839c481ed4df6f56c8b_446_0.png)

图 10-4 MessageBox2 程序的输出

除了字符串参数外，MessageBox.Show() 方法还可以接受 MessageBoxButtons、MessageBoxIcon、MessageBoxDefaultButton 和 MessageBoxOptions 参数。表 10-2 至 10-5 描述了可以发送到 MessageBox.Show() 的每个参数的所有可能值。使用这些参数的不同组合，可以为消息框对象提供多种外观。

> MessageBoxOptions 值不常用。它们列在表 10-5 中，但本章未使用。

| 成员名称 | 说明 |
| :--- | :--- |
| AbortRetryIgnore | 消息框包含 Abort、Retry 和 Ignore 按钮 |
| OK | 消息框包含一个 OK 按钮 |
| OKCancel | 消息框包含 OK 和 Cancel 按钮 |
| RetryCancel | 消息框包含 Retry 和 Cancel 按钮 |
| YesNo | 消息框包含 Yes 和 No 按钮 |
| YesNoCancel | 消息框包含 Yes、No 和 Cancel 按钮 |

表 10-2 MessageBoxButtons 值

注意 每个 MessageBoxIcon 值的描述都包含符号的典型表示。实际显示的图形取决于程序运行所在的操作系统。

| 成员名称 | 说明 |
| :--- | :--- |
| Asterisk | 消息框包含圆圈中的小写字母 i（结果与 Information 相同） |
| Error | 消息框包含红色背景圆圈中的白色 X |
| Exclamation | 消息框包含黄色背景三角形中的感叹号（结果与 Warning 相同） |
| Hand | 消息框包含红色背景圆圈中的白色 X（结果与 Stop 相同） |
| Information | 消息框包含圆圈中的小写字母 i |
| None | 消息框不包含任何符号 |
| Question | 消息框包含圆圈中的问号 |
| Stop | 消息框包含红色背景圆圈中的白色 X |
| Warning | 消息框包含黄色背景三角形中的感叹号 |

表 10-3 MessageBoxIcon 值

| 成员名称 | 说明 |
| :--- | :--- |
| Button1 | 消息框上的第一个按钮是默认按钮 |
| Button2 | 消息框上的第二个按钮是默认按钮 |
| Button3 | 消息框上的第三个按钮是默认按钮 |

表 10-4 MessageBoxDefaultButton 值

| 成员名称 | 说明 |
| :--- | :--- |
| DefaultDesktopOnly | 消息框出现在活动桌面上 |
| RightAlign | 消息框文本右对齐 |
| RtlReading | 消息框文本按从右到左的阅读顺序显示 |
| ServiceNotification | 即使没有用户登录到计算机，消息框也会出现在活动桌面上 |

表 10-5 MessageBoxOptions 值

注意 可以通过在 MessageBoxOptions 之间放置和号（&）来组合它们。在第 3 章中，你学到和号指定访问键 AND 运算符。

图 10-5 显示了一个使用多种 MessageBox.Show() 选项的应用程序。图 10-6 显示了消息框按顺序显示的方式。

```
using System;
using System.Windows.Forms;
public class MessageBoxDemo
{
    public static void Main()
    {
        string message = "This is message ";
        string caption = "Message box experiment ";
        int count = 1;
        MessageBox.Show(message + count);
        ++count;
        MessageBox.Show(message + count, caption + count);
        ++count;
        MessageBox.Show(message + count, caption + count,
            MessageBoxButtons.OKCancel);
        ++count;
        MessageBox.Show(message + count, caption + count,
            MessageBoxButtons.RetryCancel, MessageBoxIcon.Warning);
        ++count;
        MessageBox.Show(message + count, caption + count,
            MessageBoxButtons.YesNoCancel,
            MessageBoxIcon.Information,
            MessageBoxDefaultButton.Button3);
    }
}
```

图 10-5 MessageBoxDemo 程序

![](img/eb7f478c8faf5839c481ed4df6f56c8b_448_0.png)

图 10-6 MessageBoxDemo 程序的输出

当图 10-5 中第一个带阴影的语句执行时，图 10-6 中的第一个消息框出现并播放声音。只有当用户的系统有扬声器且已打开时，用户才能听到声音。此声音会提醒用户注意消息框。第一个消息框中没有标题——只有消息“This is the message!”。右上角有一个 Close 按钮。消息框是模式对话框，这意味着在用户关闭该框之前，程序无法继续。（当你关闭一个组件时，通常是按其 Close 按钮将其移除，但在某些情况下，也可以通过做出其他选择来关闭。）当用户单击 OK 或 Close 时，程序继续；在此例中，第二个消息框出现。

图 10-5 中的第二个带阴影语句创建了一个添加了标题的消息框。在图 10-6 中的第二个框里，消息会使用 count 的新值进行更新，并且计数显示在标题中。此消息框自动比第一个更宽，以容纳标题栏标题。

第三个消息框中添加了 OK 和 Cancel 按钮。OK 按钮的轮廓比 Cancel 按钮更深，这意味着 OK 按钮具有焦点。当按钮具有焦点时，不仅会在视觉上吸引用户的注意，而且如果用户按 Enter 键，与该按钮关联的操作将执行，就像用户单击了按钮一样。如果按 Tab 键或使用键盘上的左右箭头键，可以将焦点从一个按钮切换到另一个按钮。在此示例中，无论用户是按 Enter 键、关闭框还是单击两个按钮之一来关闭第三个消息框，第四个消息框都会出现。

第四个消息框包含 Retry 和 Cancel 按钮以及 Warning 图标——三角形中的感叹号。Warning 图标可能会伴随与没有警告的框不同的声音。因为你通常会在“危险”情况下使用 Warning 图标，所以声音旨在引起用户的注意。例如，如果用户在订单表上留空必填字段，或输入位数过少或过多的电话号码，你可能会使用 Warning 图标。

最后一个消息框包含 Information 图标和三个按钮。当此框出现时，最右侧的按钮具有焦点，因为 MessageBoxDefaultButton.Button3 已作为参数传递给 MessageBox.Show() 方法。

### 二真一假：创建 MessageBox

1. 你使用关键字 new 和 MessageBox 构造函数创建 MessageBox 类的新实例。
2. 消息框是模式对话框，这意味着用户必须在程序继续之前关闭该框。
3. 当按钮具有焦点且用户按 Enter 键时，与该按钮关联的操作将执行。

错误的陈述是 #1。你无法创建 MessageBox 类的新实例，因为其构造函数不是公共的。相反，你使用静态类方法 Show() 来显示消息框。

