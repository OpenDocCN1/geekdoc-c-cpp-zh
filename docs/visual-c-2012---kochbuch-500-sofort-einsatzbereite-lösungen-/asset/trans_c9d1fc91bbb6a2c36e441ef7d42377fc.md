

- 如果同时设置了 Left 和 Right 的值，控件将在考虑 Margin 和 Padding 值的前提下调整单元格的宽度。Top 和 Bottom 的锚定行为类似。

- 如果子控件的 Column 和 Row 属性为 -1，控件在运行时将移动到第一个空单元格。空单元格从左上到右下进行查找。

## R85 使用上下文菜单

几乎每个 Windows 应用程序都提供各种上下文敏感的弹出菜单。这些菜单在右键单击界面上的特定对象后出现。以下小型测试程序展示了如何快速为自己的程序添加此类菜单。顺便演示了共享事件处理程序的使用以及 if-else 和 switch-case 结构的应用。

## 界面

在启动窗体 Form1 上放置一个 TextBox 和一个 ContextMenuStrip。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_256_0.png)

单击一次 ContextMenuStrip 组件，菜单编辑器将出现在 Form1 左上角。请按图所示在那里输入菜单行。

注意：要输入分隔符，只需输入一个字符 "-".

## 源代码

```
public partial class Form1 : Form
{
    ...
}
```

每个菜单项和其他任何组件一样都是一个对象，因此也拥有属性和方法。与按钮类似，但只有一个重要事件，即 Click 事件。

我们为所有菜单对象使用一个共享的事件处理程序：

```
private void menüItem_Click(object sender, EventArgs e)
{
    switch ((sender as ToolStripMenuItem).Text)
    {
        case ("Text schwarz"): textBox1.ForeColor = Color.Black; break;
        case ("Text rot"): textBox1.ForeColor = Color.Red; break;
        case ("Text grün"): textBox1.ForeColor = Color.Green; break;
        case ("Text löschen"): textBox1.ForeColor.Clear(); break;
    }
}
```

由于上述事件处理程序不是通过 Visual Studio IDE 生成的，我们必须自己确保各个菜单项的 Click 事件与上述事件处理程序相连接。我们在加载 Form1 时完成此操作：

```
private void Form1_Load(object sender, EventArgs e)
{
    textSchwarzToolStripMenuItem.Click += new System.EventHandler(menüItem_Click);
    textRotToolStripMenuItem.Click += new System.EventHandler(menüItem_Click);
    textGrünToolStripMenuItem.Click += new System.EventHandler(menüItem_Click);
    textLöschenToolStripMenuItem.Click += new System.EventHandler(menüItem_Click);
}
```

## 测试

启动程序并在 TextBox 上方按下右键。会发生——什么事也没有！这不奇怪，因为 textBox1 怎么会知道已为其分配了弹出菜单呢？

因此，请将 textBox1 的 ContextMenuStrip 属性设置为 contextMenuStrip1！该标识符在旁边的小下拉框中提供：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_258_0.png)

补上此疏忽后，您可以通过上下文菜单更改 TextBox 的字体颜色，并清除其内容。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_258_1.png)

注意：通过在运行时设置 Visible、Enabled、Checked 等属性（参见属性窗口），您可以使菜单项消失、禁用或添加勾选标记。

## R86 实践简单数据绑定

本示例展示了如何将存储在泛型列表中的对象绑定到任意控件。

要研究替代方案，我们推荐：

- R10 在数组中使用结构变量
- R81 在 ListBox/ComboBox 中显示对象

## 界面

输入掩码几乎不需要进一步说明：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_259_0.png)

在属性窗口中将 bindingNavigator1 的 BindingSource 属性连接到 bindingSource1！

## 类 CPerson 的源代码

人员数据存储在由类 CPerson 生成的对象中：

```
Die Personendaten sind in Objekten abgelegt, die aus der Klasse CPerson erzeugt werden:
public class CPerson
{

Die Zustandsvariablen:

private string _vorname, _nachname;
private DateTime _geburt;
private bool _student;

Ein Konstruktor initialisiert die Zustandsvariablen:

public CPerson(string vorname, string nachname, string geburt, bool student)
{
 this._vorname = vorname;
 this._nachname = nachname;
 this._geburt = Convert.ToDateTime(geburt);
 this._student = student;
}

Die Zugriffsmethoden für die Eigenschaften:

public string Vorname
{
 get { return this._vorname; }
 set { this._vorname = value; }
}

public string Nachname
{
    get { return this._nachname; }
    set { this._nachname = value; }
}

public bool Student
{
    get { return this._student; }
    set { this._student = value; }
}

public string Geburtstag
{
    get { return this._geburt.ToShortDateString(); }
    set { this._geburt = Convert.ToDateTime(value); }
}
```

**注意：** 最清晰的做法是将上述代码保存在单独的类模块 CPerson.cs 中，其框架代码可通过菜单“项目|添加类...”生成。

## Form1 的源代码

```
public partial class Form1 : Form
    {
        ...
    }
```

包含数据的泛型列表应在类级别可用：

```
private List<CPerson> Persons = new List<CPerson>();
```

加载 Form1 时需要进行重要准备：

```
private void Form1_Load(object sender, EventArgs e)
    {
    }
```

用一些人员对象填充列表：

```
Persons.Add(new CPerson("Maxehl", "Müller", "3.2.1953", false));
Persons.Add(new CPerson("Siegbast", "Senf", "5.11.1981", true));
Persons.Add(new CPerson("Tobalt", "Müller", "13.6.1979", true));
Persons.Add(new CPerson("Wahnfried", "Wagner", "15.12.1975", true));
Persons.Add(new CPerson("Susi", "Sorglos", "28.5.1973", false));
```

将 BindingSource 与列表连接：

```
bindingSource1.DataSource = Persons;
```

将 TextBox 的 Text 属性绑定到 BindingSource：

```
textBox1.DataBindings.Add("Text", bindingSource1, "Vorname");
textBox2.DataBindings.Add("Text", bindingSource1, "Nachname");
textBox3.DataBindings.Add("Text", bindingSource1, "Geburtstag");
checkBox1.DataBindings.Add("Checked", bindingSource1, "Student");
```

## 测试

程序启动后即可浏览现有记录：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_261_0.png)

编辑和删除记录也是可能的，但未实现数据持久性，即，程序结束后所有所做的更改都将丢失。一个解决方案显示：

- R359 读取和写入顺序文件

## R87 将应用程序设置绑定到控件

通过 ApplicationSettings 属性，控件可以在设计时绑定到您在配置文件 (App.config) 中注册的应用程序或用户特定属性。此外，还为根据用户需求对程序进行后续调整提供了便捷的方式。

## App.config

您可以在解决方案资源管理器中查看您的项目是否已包含 App.config：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_262_0.png)

如果缺少 app.config 条目，必须首先通过菜单“项目/添加新项...”添加一个应用程序配置文件：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_262_1.png)

## 界面

在启动窗体 Form1 上放置一个吸引人的 Label 和一个 Button。此外，还需要一个 ToolTip 控件。

通过在属性窗口中将 ToolTip 属性设置为带有相应文本的 toolTip1，为这两个控件和窗体提供提示信息：

