

由于我们想要“像专业人士一样”编程，并严格遵循 Microsoft 规范，因此工作量略大（额外的类 CInfoChangedEventArgs）。

## 界面

这与前一个示例相同。

## CInfoChangedEventArgs 和 InfoChangedHandler

在单独的类中定义事件参数：

```csharp
public class CInfoChangedEventArgs : EventArgs
{
   private object _number;
   public CInfoChangedEventArgs(object nr)
   {
      _number = nr;
   }
   public string Info
   {
      get
      {
         return _number.ToString();
      }
   }
}
```

我们也可以在此处定义事件委托：

```csharp
public delegate void InfoChangedHandler(object sender, CInfoChangedEventArgs e);
```

## CDaten

在数据类中，现在也必须处理来自窗体的 InputChanged 事件：

```csharp
public class CDaten
{
   private int _wert;
   public event InfoChangedHandler NumberChanged;
   public void OnNumberChanged(string s)
   {
      if (!Int32.TryParse(s, out _wert))
         _wert = 0;
      else if (_wert > 50)
         _wert = 50;

      if (this.NumberChanged != null)
          this.NumberChanged(this, new CInfoChangedEventArgs(_wert));
   }

   public void updateNumber(object sender, CInfoChangedEventArgs e)
   {
       OnNumberChanged(e.Info);
   }
}
```

## Form1 和 Form2

需要向两个窗体添加一个 InputChanged 事件，该事件在文本框的标准 KeyUp 事件处理程序中触发，并将文本框的内容传递给它：

```csharp
public partial class Form1 : Form
{
    ...
}
```

显示数据：

```csharp
public void updateDisplay(object sender, CInfoChangedEventArgs e)
{
    textBox1.Text = e.Info;
}
```

声明事件：

```csharp
public event InfoChangedHandler InputChanged;

private void textBox1_KeyUp(object sender, KeyEventArgs e)
{
    if (this.InputChanged != null)
        this.InputChanged(this, new CInfoChangedEventArgs(textBox1.Text));
}
```

## MainForm

```csharp
public partial class MainForm : Form
{
    private CDaten daten = new CDaten();
    private Form1 frm1 = new Form1();
    private Form2 frm2 = new Form2();

    public MainForm()
    {
        InitializeComponent();
        frm1.Show();
        frm2.Show();
    }
}
```

请将以下代码视为一个“控制柜”，其中各个对象彼此“连线”：

```csharp
private void checkBox1_CheckedChanged(object sender, EventArgs e)
{
    if (checkBox1.Checked)
    {
        daten.NumberChanged += frm1.updateDisplay;
        frm1.InputChanged += daten.updateNumber;
    }
    else
    {
        daten.NumberChanged -= frm1.updateDisplay;
        frm1.InputChanged -= daten.updateNumber;
    }
}
```

第一个窗体观察数据对象：`daten.NumberChanged += frm1.updateDisplay;`

数据对象观察第一个窗体：`frm1.InputChanged += daten.updateNumber;`

第一个窗体停止观察数据对象：`daten.NumberChanged -= frm1.updateDisplay;`

数据对象停止观察第一个窗体：`frm1.InputChanged -= daten.updateNumber;`

对于第二个窗体对象也是如此：

```csharp
private void checkBox2_CheckedChanged(object sender, EventArgs e)
{
    if (checkBox2.Checked)
    {
        daten.NumberChanged += frm2.updateDisplay;
        frm2.InputChanged += daten.updateNumber;
    }
    else
    {
        daten.NumberChanged -= frm2.updateDisplay;
        frm2.InputChanged -= daten.updateNumber;
    }
}
```

## 类图

在类图中，可以直观地查看参与事件模式的对象之间的关系。例如，您可以看到数据类不再被直接引用，因为所需信息包含在类型化的传递对象 e 中。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_197_0.png)

## 测试

起初您可能不会发现与前一个示例有任何区别。但您可能会注意到一个“细微差别”，即取消订阅窗体时，其输入也会从数据对象中干净地解耦。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_198_0.png)

## 备注

- 参与事件模式的三个对象中，没有任何一个对象持有对另一个对象的引用，完整的消息通信均通过事件进行。
- 输入一个值会触发一条事件链：文本框的标准 KeyUp 事件之后是 InputChanged 事件，该事件在数据类的事件处理程序中被处理，并进而触发 NumberChanged 事件。但该事件已由两个窗体订阅，并更新它们的显示。
- 有关详细示例，请参阅
  - R500 实践干净的多层设计

## R62 将对象树保存在泛型列表中

与过时的 ArrayList 相比，泛型 List 类具有显著优势，尤其是省去了繁琐的类型转换。不仅简单对象，还可以使用 BinaryFormatter 方便地序列化或反序列化完整的对象树，以永久保存数据。

我们将以一个可扩展的国际象棋数据库为例进行演示，您可以在其中保存任意多盘棋局¹。

> 注意：本示例不使用数据库，而是使用简单的二进制文件作为存储介质！

¹ 要理解本示例的含义，无需是国际象棋玩家。

### 界面

启动 Visual Studio 并打开一个新的 Windows 窗体应用程序。在启动窗体 Form1 上，左侧放置一个 GroupBox。在其中放置三个 TextBox 控件和一个 BindingNavigator，它停靠在底部（Dock = Bottom），并将其重命名为 BNPartien。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_199_0.png)

在右侧放置一个 DataGridView 组件。再添加两个 BindingSource 组件，并将其重命名为 BSPartien 和 BSZüge。现在将 BNPartien 的 BindingSource 属性连接到 BSPartien。

通过“项目/添加类...”菜单，将 CZug、CPartie 和 CSchachDB 类添加到项目中，这些类都参与对象树。所有类都配备了 Serializable 特性，因为我们不仅要在内存中保存对象树，还要将其保存到硬盘上。

### CZug 类

该类表示一个双步及其注释（为简单起见，所有属性均为自动实现）：

```csharp
[Serializable] public class CZug
{
    public string Weiss { get; set; } // Zug des Weiss-Spielers, z.B. "d2-d4"
    public string Schwarz { get; set; } // Antwortzug des Schwarz-Spielers, z.B. "d7-d5"
    public string Kommentar { get; set; } // z.B. "Geschlossene Eröffnung"
}
```

### CPartie 类

```csharp
[Serializable] public class CPartie
{
}
```

泛型列表存储一盘棋的所有步法：

```csharp
private IList<CZug> _züge;
```

在构造函数中创建（最初为空）的步法列表：

```csharp
public CPartie()
{
    _züge = new List<CZug>();
}
```

访问步法列表：

```csharp
public IList<CZug> Züge
{
    get { return _züge; }
    set { _züge = value; }
}
```

一些自动实现的属性：

```csharp
public DateTime Datum { get; set; } // Datum der Partie
public string Weiss { get; set; } // Name des Weiss-Spielers
public string Schwarz { get; set; } // Name des Schwarz-Spielers
```

### CSchachDB 类

这是我们对象树的根类。

```csharp
[Serializable] public class CSchachDB
{
}
```

以下（泛型）列表存储数据库中的所有棋局：

```csharp
private IList<CPartie> _partien;
```

在构造函数中创建（最初为空）的棋局列表：

```csharp
public CSchachDB()
{
    _partien = new List<CPartie>();
}
```

访问棋局列表：

```csharp
public IList<CPartie> Partien
{
    get { return _partien; }
    set { _partien = value; }
}
```

