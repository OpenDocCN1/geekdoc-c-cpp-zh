

- 这些函数区分大小写；因为它们是内置函数（即，Unity为您提供的函数），Unity期望它们拼写和大小写完全正确；否则，它会假设您编写的方法服务于不同的目的（即，我们稍后会再回到这种类型的错误）。

所以让我们开始编写代码。

- 首先，让我们创建一个名为 number 的整型变量作为私有成员变量。

- 在方法 Start 之前键入以下代码：

```
private int number;
```

如您所见，该变量在任何方法之外但在类 MyFirstScript 内部声明，这意味着它是一个成员变量。访问修饰符 private 指定该变量仅可由类 MyFirstScript 访问。

- 然后，我们可以声明一个名为 myName 的字符串变量。在上一条声明之后键入以下代码。

```
private string myName;
```

- 然后在方法 Start 内部（即其花括号内的任何位置）键入以下代码。

```
number = 1;
```

- 此代码将变量 number 设置为 1；该变量在脚本开头作为成员变量声明，可以从类 MyFirstScript 内的任何位置访问，包括从方法 Start 内部访问。

- 然后在方法 Start 的上一条语句之后键入以下代码（如果您愿意，可以将单词 Patrick 替换为您自己的姓名）：

```
myName = "Patrick";
```

- 输入此行时，请确保变量名拼写正确且大小写正确（即，大写 N）。

- 然后在上一条语句之后键入以下代码，以在 Console 窗口中显示一条消息。

```
print ("Hello" + myName + "Your number is "+number);
```

- 这应在 Unity 的 Console 窗口中打印消息 "Hello Patrick Your number is 1"。此窗口显示来自 Unity 的错误消息或来自代码的消息。您可能会注意到单词 Patrick 周围的引号，这意味着文本 Hello 将被显示，我们将向其添加变量 myName 的值。因此，这两个字符串将被连接（即，分组）以形成一个动态句子，其内容将取决于变量 myName 和 number 的值。

此时，您的代码应如下所示（如果不是，您可以使用下一个代码片段作为模板）：

```
using UnityEngine;
using System.Collections;

public class MyFirstScript : MonoBehaviour
{
    // Use this for initialization
    private int number;
    private string myName;

    void Start ()
    {
        number = 1;
        myName = "Patrick";
        print ("Hello"+ myName + "Your number is "+number);
    }

    // Update is called once per frame
    void Update ()
    {

    }
}
```

- 此时，我们可以保存脚本（CTRL + S）并返回 Unity（ALT + TAB）。

- 在 Unity 中，将脚本 **MyFirstScript** 拖放到空对象 example_for_scripting 上，如下图所示。

![](img/1505e1cd164d9e83b2232566fbbd627b_86_0.png)

图 2-4：将脚本链接到对象

- 之后，如果您在层级结构中单击对象 example_for_scripting，现在应在 Inspector 窗口中看到该脚本已成为该对象的一个组件。

- 查看 Console 窗口以查看是否有任何错误；窗口应为空（即，无错误）。如果有任何警告，您可以暂时忽略它们（这不会阻止场景运行）。

- 现在我们可以运行场景（CTRL + P）；在运行场景并查看 Console 窗口（SHIFT + CTRL + C）时，我们应看到消息“Hello Patrickyour number is 1”。

![](img/1505e1cd164d9e83b2232566fbbd627b_87_0.png)

图 2-5：在 Console 窗口中显示消息 - 第 1 部分

- 您可能会注意到单词 Patrick 和 your 之间缺少空格，我们可以相应地更正。为此，我们可以返回代码编辑器（例如，Mono Develop）来修改脚本，并按如下方式添加空格（在单词 Hello 和 is 之后，以及单词 your 之前）：

```
print("Hello " + myName + " your number is "+number);
```

> 当我们返回 Unity 时，可以通过单击名为“清除”的选项卡来清除控制台窗口，如下图所示。但是，为了确保每次运行场景时都清除控制台窗口，我们也可以单击标记为“播放时清除”的选项卡。这确保每次运行场景时都清除控制台窗口，避免用可能过时或无关的消息使控制台窗口变得杂乱。

- 在运行场景时，我们可以看到消息已修改为在单词 Patrick 和 your 之间包含一个空格。

![](img/1505e1cd164d9e83b2232566fbbd627b_87_1.png)

图 2-6：在控制台窗口中显示消息 - 第 2 部分

就这样！我们已使用内置方法 Start 和一些变量（更具体地说是全局变量）创建了第一个脚本。这些变量的类型为整型和字符串。同样，这些变量是全局的，因为它们在脚本开头和任何方法之外声明。因此，它们可以在整个脚本中使用。完整脚本应如下一个代码片段所示。

```
using UnityEngine;
using System.Collections;
public class MyFirstScript : MonoBehaviour
{
    // Use this for initialization
    private int number;
    private string myName;

    void Start ()
    {
        number = 1;
        myName = "Patrick";
        print("Hello " + myName + "Your number is " +number);
    }
    // Update is called once per frame
    void Update ()
    {
    }
}
```

## 使用 UPDATE 函数

现在让我们使用方法 Update 在 Console 窗口中显示另一条消息。同样，此方法每帧都会被调用（即，每次刷新屏幕时），因此在此方法中打印的任何消息都将无限期地每帧显示。

- 切换到 Unity。
- 双击脚本 MyFirstScript 以打开它。
- 在 Mono Develop（或您选择的任何其他代码编辑器）中，在方法 Update 的花括号内键入以下代码：

```
print (myName);
```

- 保存您的代码（CTRL + S 或 Mac 用户的 APPLE + S）。
- 切换到 Unity 并运行场景（CTRL + P）。

您应看到消息 **Patrick**（或您自己的姓名）无限期地显示。在下图中，我们可以看到几秒钟后消息显示了 148 次。

![](img/1505e1cd164d9e83b2232566fbbd627b_89_0.png)

图 2-7：使用“折叠”选项 - 第 1 部分

代码运行良好；但是，由于消息显示次数太多，我们已看不到来自 **Start** 函数的第一条消息。这是因为控制台被数百条相同的消息淹没，为了清理控制台，我们可以单击 **Console** 窗口中标记为 **折叠** 的选项卡。

> **折叠** 选项确保相同的消息仅显示一次，并附带一个数字，指示它们被列出的次数。

如果我们停止游戏，按下 **折叠** 选项，然后再次运行场景，**Console** 窗口应如下图所示。

![](img/1505e1cd164d9e83b2232566fbbd627b_89_1.png)

图 2-8：使用“折叠”选项 - 第 2 部分

如我们所见，**Start** 方法的消息被显示（一次），而 **Update** 方法的消息显示一次，但控制台指示它已被发出 223 次。

## 创建局部变量

此时，代码运行良好，我们已创建两个成员变量：**number** 和 **myName**。这两个变量在整个类中均可访问；但是，为了尝试局部变量，我们也可以创建仅可从一个方法访问的变量。那么让我们来试验一下。

- 切换回您的代码编辑器（例如，Mono Develop）。

- 删除或注释我们刚刚在 **Update** 函数中创建的代码。要注释代码，您可以使用双正斜杠，如下一个代码片段所示。

