

## 定义

Lua 是葡萄牙语中“月亮”的意思。官方拼写是 LUA，全大写，但我更喜欢不全大写拼写，因为这会让读者误以为它是缩写而不是单词。

## 安装 LuaInterface

编译 LuaInterface 项目后，你会得到一个名为 LuaInterface.dll 的文件，其中包含该项目的 .NET 程序集。你还需要 Lua 运行时库文件 lua51.dll。将 LuaInterface.dll 和 lua51.dll 复制到任何需要 Lua 支持的项目中，即可完成设置。（另请注意，这些文件必须始终随你的游戏一起分发。）无论你是自己编译的还是从章节资源文件中复制的，都要创建一个新的 C# 项目。然后，打开“项目”菜单并选择“添加引用”。找到 LuaInterface.dll 文件并选择它，如图 15.5 所示。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_444_0.png)

图 15.5 将 LuaInterface.dll 文件添加到项目中。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_445_0.png)

图 15.6 本项目中引用的组件列表。

项目看起来似乎没有任何变化。要验证组件是否已添加，打开“项目” > “属性”，并切换到“引用”选项卡，你应该能在项目可用的其他组件中看到该组件。参见图 15.6。

## 测试 LuaInterface

下面是我们的第一个简短示例程序，用于加载 Lua 脚本文件。该程序的窗体包含一个 TextBox 控件，用作简单的控制台，用于打印来自 Lua 脚本和我们的 Basic 代码的文本。图 15.7 显示了程序的运行结果。

```csharp
public partial class Form1 : Form
{
    private TextBox textBox1;
    public Lua lua;

    public Form1()
    {
```

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_446_0.png)

图 15.7 我们现在为游戏拥有了 Lua 脚本语言支持。

```csharp
            InitializeComponent();
        }

        private void Form1_Load(object sender, EventArgs e)
        {
            this.Text = "Lua Script Demo";
            textBox1 = new TextBox();
            textBox1.Dock = DockStyle.Fill;
            textBox1.Multiline = true;
            textBox1.Font = new Font("System", 14, FontStyle.Regular);
            this.Controls.Add(textBox1);

            //create lua object
            lua = new Lua();

            //link a C# function to Lua
            lua.RegisterFunction("DoPrint", this, this.GetType().
                GetMethod("DoPrint"));

            //load lua script file
            lua.DoFile("script.lua");

            //get globals from lua
            string name = lua.GetString("name");
            double age = lua.GetNumber("age");

DoPrint("name = " + name);
DoPrint("age = " + age.ToString());
}

//this function is visible to Lua script
public void DoPrint(string text)
{
    textBox1.Text += text + "\r\n";
}
}
```

## 提示

LuaInterface.dll 需要 .NET Framework 2.0，而不是 3.5 等后续版本。如果你使用的是 Visual C# 2010，它将默认使用后续版本的 .NET Framework。要使 LuaInterface 与你的 Visual C# 2010 项目配合使用，你可能需要切换到 .NET Framework 2.0（可通过“项目属性”完成）。你还可能需要手动将目标从“任何 CPU”设置为“x86”，以便 Lua 库能与 Visual C# 2010 配合使用。

首先，创建 TextBox 控件并将其添加到窗体，Multiline 属性设置为 true，以便控件像画布而不是输入字段一样工作。

接下来，创建 LuaInterface.Lua 对象。然后使用名为 lua 的该对象来注册一个名为 DoPrint() 的 C# 函数（注意，它必须声明为 public 作用域，Lua 才能看到它）。接着，调用 lua.DoFile() 来加载 script.lua 文件中的脚本代码。该文件必须位于编译时生成可执行文件的 \bin\Debug 文件夹中。因此，我们可以将脚本文件视为任何游戏资源文件，相当于位图文件或音频文件。

调用 DoFile() 时，它不仅打开脚本文件，还执行代码。这是打开脚本文件的两种方式之一。第二种方法是使用 LoadFile() 代替，它只是将脚本加载到内存中，注册函数和全局变量，但尚未开始执行语句。

脚本加载并运行后，我们就可以访问 lua 对象来从 lua 对象中检索全局变量，以及调用脚本代码中的函数。在此示例中，我们只获取两个全局变量（name 和 age）并打印它们的值。这表明 Lua 可以看到我们的 Basic 函数并调用它，并且我们可以访问全局变量，这是最重要的事情！

以下是本项目的 script.lua 文件：

```
--This is my first Lua Script!
--create some globals
name = "Rich Golden"
age = 24
--call a function in the program
DoPrint('Welcome to . . . VERSION')
```

script.lua 文件的最后一行调用 DoPrint()，它不是 Lua 函数；它是我们 C# 程序中的一个函数！一旦使用 RegisterFunction() 将函数注册到 Lua，它就对脚本代码可见了。

## 提示

你是否注意到脚本文件最后一行中那个看起来奇怪的点对？双点号是 Lua 中合并字符串的方法（也称为连接）。

## 与 Lua 共享瓦片数据

既然我们在项目中建立了 Lua 连接，就应该让 Lua 访问游戏引擎。我希望能够通过函数调用将游戏世界滚动到任何位置，以及读取瓦片地图上任何瓦片的数据，包括玩家当前位置下方的瓦片，原因显而易见。完成这些操作后，就可以通过关卡编辑器向瓦片地图添加 Lua 函数了。到那时，游戏引擎对游戏代码的影响就会减小。引擎中的任何变量都可以作为全局变量发送到 Lua 代码，反之亦然！这种合作水平加上 Lua 脚本的运行时解释，使其成为游戏中极其宝贵的补充。

## 提示

如果出现下面所示的不寻常运行时错误，通常意味着程序找不到 lua51.dll 文件，而该文件是 LuaInterface.dll 的依赖项。请确保两个 dll 文件都位于项目的 .\bin\Debug 文件夹中。

> 类型为 'System.InvalidOperationException' 的未经处理的异常在 Lua Script Demo.exe 中发生。其他信息：创建窗体时出错。有关详细信息，请参见 Exception.InnerException。错误是：无法加载文件或程序集 'lua51, Version=0.0.0.0, Culture=neutral, PublicKeyToken=e1f1b15b02227b8a' 或其依赖项之一。系统找不到指定的文件。

## 将脚本纳入引擎

地牢爬行者源代码的好处在于，所有“大块”都在 Form1_Load() 中初始化的类中。此外，所有实际工作都在 doUpdate() 函数中完成，该函数调用 doScrolling()、doMonsters()、doHero() 等。这是构建游戏的一种非常干净的方式，因为可以轻松向其中添加新内容，并且可以一目了然地看到游戏中发生的情况，而无需在数百行代码中艰难查找，这些代码会使这些主函数变得混乱。这种代码结构还使得可以用 Lua 脚本化其中的大部分内容。

为了让脚本有东西可操作，我们需要调用脚本文件中的一个函数。打开脚本时，如果没有函数，则它只是被解析，不会再进行更多处理。你可以继续使用脚本全局变量，但除非你从 C# 游戏代码告诉它做某事，否则脚本中不会有任何工作发生。在我们的 Form1_Load() 源代码中，有一个名为 doUpdate() 的函数，它执行计时、调用所有更新函数、在屏幕上显示信息等——换句话说，这是我们的干活函数，游戏的核心循环。我们将把 Lua 更新与其他“do”函数一起插入到游戏循环中。

## 提示

> script.lua 文件必须位于 \bin\Debug 文件夹中，就像位图文件和其他资源一样。

游戏的所有组件都可以通过脚本函数选择性加载，并且脚本几乎完全控制默认 C# 代码（在 Form1_Load() 和 doUpdate()）中发生的情况。让我们简要回顾一下可用的属性。请注意，大多数属性都是只读属性。对它们进行更改不会影响游戏，因为它们只是旨在向脚本提供信息。例外是 Scroll1X 和 Scroll1Y，它们既发送到脚本，也从脚本发送回 C#，因此你可以使用这些属性更改玩家在世界中的当前位置。打开最终项目以查看这些脚本函数的实际效果。

- WindowTitle
- Scroll1X

