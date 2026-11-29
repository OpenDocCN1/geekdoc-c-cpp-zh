

```
} get { return (CPerson)_person; }
}

任意整数（用作指定事件处理的附加信息的参数）：

public int Info
{
    get { return (int)_info; }
}
```

## 事件逻辑

我们现在拥有完成上面开始的 CDaten 类并添加事件逻辑的手段。如下图所示，这里包含两个方法（OnPersonChanged 和 UpdateData）以及一个事件（Person_Changed）。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1501_0.png)

...

我们使用之前定义的委托类型来声明事件 Person_Changed：

```
public event MyEventHandler Person_Changed;
```

当数据更改时应始终触发该事件。根据 MS 约定，事件应始终在特定方法内触发，该方法的名称由事件名称加前缀 On 组成：

```
protected void OnPersonChanged(CPerson ps)
{
```

必须注册至少一个事件处理程序，即至少有一个观察者订阅了该事件：
if (Person_Changed != null)

将 sender 参数（此处为 this）以及 MyEventArgs 类的一个实例传递给该事件。后者通过构造函数调用，使用 CPerson 的一个实例（此处为 ps）和记录指针的当前位置 pos 进行初始化：
Person_Changed(this, new MyEventArgs(ps, pos));

最后，我们还需要编写一个事件处理程序，但它与刚刚定义的事件无关，而是用于处理来自用户界面的事件（有关 Btn_Clicked 事件的定义，请参见 Form1 类）。该处理程序的任务是保存来自 UI 的输入值：
public void UpdateData(object sender, MyEventArgs e)

向前翻页：
if ((e.Info == 1) && (pos < pmax - 1))
{

保存当前记录：
pliste[pos] = e.Person;

切换到下一个位置：
pos++;
}

向后翻页：
if ((e.Info == 2) && (pos > 0))
{

保存当前记录：
pliste[pos] = e.Person;

切换到上一个位置：
pos--;
}

在任何情况下，都会触发 Person_Changed 事件，以便在翻页后触发 UI 更新：
this.OnPersonChanged(pliste[pos]);
}
}

## 用户界面

现在是时候来处理观察者，即用户界面了。与传统的编程实践不同，UI 不再是应用程序的核心，最终，下图所示的 UI 只是众多可能的观察者之一。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1503_0.png)

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1503_1.png)

将 ControlBox 属性设置为 false，以防止表单被用户单独关闭。

在 UI 纯粹主义者看来，将 UI 与业务逻辑过度耦合是一项严重的罪过。他遵循以下经验法则：

注意：UI 是无状态且被动的，它不具备任何智能（因此也没有输入验证！），仅反映数据的状态。

```
public partial class Form1 : Form
{
```

你在这里找不到状态变量，因为设计良好的 UI 是愚蠢且无状态的！

...

以下方法使用参数 0 触发 OnClicked 事件（见下文）。作为对此事件的响应，CDaten 类会触发 Person_Changed 事件，从而在注册完成后立即显示第一条记录：

```
public void Init()
{
    this.OnClicked(0);
}
```

以下方法以 CPerson 对象形式提供输入表单的当前值：

```
private CPerson getUI()
{
    CPerson ps = new CPerson();
    ps.VorName = textBox1.Text;
    ps.NachName = textBox2.Text;
    ps.Geburt = textBox3.Text;
    ps.Student = checkBox1.Checked;
    return ps;
}
```

以下是上述方法的对应方法，它根据传入的 CPerson 对象和传入的位置设置输入表单：

```
private void setUI(CPerson ps, int pos)
{
    label1.Text = (pos+1).ToString();
    textBox1.Text = ps.VorName;
    textBox2.Text = ps.NachName;
    textBox3.Text = ps.Geburt;
    checkBox1.Checked = ps.Student;
}
```

UI 元素背后的事件代码与你可能迄今所实践的传统编程有显著不同。它不处理信息（例如调用对象的方法），而仅仅是触发自定义事件！

以下两个事件处理程序可以由 IDE 自动生成：

```
Vorwärts blättern:
private void button1_Click(object sender, EventArgs e)
{
}
```

```
Benutzerdefiniertes Ereignis auslösen (1 = vorwärts):
this.OnClicked(1);
}
```

```
Rückwärts blättern:
private void button2_Click(object sender, EventArgs e)
{
}
```

```
Benutzerdefiniertes Ereignis auslösen (2 = rückwärts):
this.OnClicked(2);
}
```

```
Das benutzerdefinierte Ereignis:
public event MyEventHandler Btn_Clicked;
```

使用此事件，将 UI 的当前显示作为 CPerson 对象（getUI）传输。此外，还会传递一个包含附加信息的参数 m：

```
protected void OnClicked(int m)
{
 if (Btn_Clicked != null)
 Btn_Clicked(this, new MyEventArgs(this.getUI(), m));
}
```

最后：用于处理传入数据事件的事件处理程序：

```
public void updateUI(object sender, MyEventArgs e)
{
 setUI(e.Person, e.Info);
}
```

## 备注

- 细心的读者不会忽略，在数据输入时，主体（类 `CDaten`）和观察者（类 `Form1`）的角色已经互换。不过这无需担忧，因为 `CDaten` 类又如何能得知用户进行了输入呢？也就是说，在我们的程序中，`CDaten` 类必须“观察” `Form1` 类，反之亦然。正如你所见，观察者模式并不受僵化规则的约束，而是开放于各种诠释。

- 我们有意省略了输入验证和错误处理。这些原则上也不应出现在干净的 UI 中！

- UI 仅通过事件与底层业务或数据层进行通信。

- 理想的 UI 是无状态且被动的，它不具备任何智能（因此也没有输入验证！），仅反映数据的状态（通常 UI 和数据之间还有业务逻辑）。

### 数据持久性

我们辛苦输入的记录自然应该超越程序的结束，并在重新启动程序后再次可用。使用 System.Runtime.Serialization.Formatters.Binary 命名空间中的类，可以方便地序列化完整对象并将其保存到文件中，而无需关心单个数据类型。

静态类 CPersistenz 导出了 readFile 和 writeFile 方法。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1506_0.png)

```
```csharp
using System.IO;
using System.Runtime.Serialization.Formatters.Binary;

public static class CPersistenz
{
```
```

我们省去了繁琐的文件对话框，直接在应用程序目录下以固定名称创建文件：
private const string pfad = "Personen.dat";

readFile 方法接收所需的记录数量作为参数，返回值是装满记录或为空的数组：
public static CPerson[] readFile(int pmax)

首先，我们需要创建并初始化对象数组：
CPerson[] pliste = new CPerson[pmax];
for (int i = 0; i < pmax; i++)
pliste[i] = new CPerson();

