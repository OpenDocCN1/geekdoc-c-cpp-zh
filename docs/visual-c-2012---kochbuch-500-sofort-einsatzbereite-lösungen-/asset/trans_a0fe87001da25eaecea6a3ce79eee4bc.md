

## 函数、过程、方法

| VB | C# |
|---|---|
| Function Kugel(ByVal ra As Double, _<br>    ByVal sg As Double) As Double<br>    Dim vol As Double = _<br>    4 / 3 * Math.PI * Math.Pow(ra, 3)<br>    Return sg * vol<br>End Function | double Kugel(double ra, double sg)<br>{<br>    double vol =<br>    4 / 3.0 * Math.PI * Math.Pow(ra, 3);<br>    return(sg * vol);<br>} |
| Sub Kugel(ByVal ra As Double, _<br>    ByVal sg As Double)<br>    Dim vol As Double =<br>    4 / 3 * Math.PI * Math.Pow(ra, 3)<br>    gew = sg * vol<br>End Sub | void Kugel(double ra, double sg)<br>{<br>    double vol =<br>    4 / 3F * Math.PI * Math.Pow(ra, 3);<br>    gew = sg * vol;<br>} |
| Declare Function GetDC Lib "user32" _<br>    Alias "GetDC" (ByVal hWnd As Integer) _<br>    As Integer<br>...<br>Dim dc As Integer = GetDC(0) | [DllImport("user32.dll")]<br>    static extern int GetDC(int hWnd);<br>...<br>int dc = GetDC(0); |

- VB 区分函数和过程，C# 只知道带有或不带有 (_void_) 返回值的方法。
- 在 C# 中，调用方法时基本上都要对参数列表加括号，即使它是空的：

```
textBox1.Text = euro.ToString();
```

## 类定义

| VB | C# |
|---|---|
| Public Class CKunde<br>    Public Shared Const mwst As Double = 0.19<br>    Private _anrede, _name As String<br>    Public Sub New(ByVal anr As String, _<br>        ByVal nam As String)<br>        _anrede = anr; _name = nam<br>    End Sub<br>    Public Property name() As String<br>        Get<br>        Return _name<br>End Get<br>Set(ByVal Value As String)<br>    _name = Value<br>End Set<br>End Property<br><br>Public Function adresse() As String<br>    Dim s As String = _anrede & " " & _name<br>    Return s<br>End Function<br>End Class | public class CKunde<br>{<br>    public static const double mwst = 0.19;<br>    private string _anrede, _name;<br>    public CKunde(string anr, string nam)<br>    {<br>        _anrede = anr; _name = nam;<br>    }<br>    public string name<br>    {<br>        get<br>        {<br>            return _name;<br>        }<br>        set<br>        {<br>            _name = value;<br>        }<br>    }<br><br>    public string adresse()<br>    {<br>        string s = _anrede + " " + _name;<br>        return(s);<br>    }<br>} |

## 创建对象

| VB | C# |
|---|---|
| Private kunde As CKunde<br>kunde = New CKunde("Frau", "Maus")<br><br>Private kunde As New CKunde("Frau", "Maus") | private CKunde kunde;<br>kunde = new CKunde("Frau", "Maus");<br><br>private CKunde kunde = new CKunde("Frau",<br>"Maus"); |

## 定义和触发事件

| VB | C# |
|---|---|
| Public Event ereignis(_<br>    ByVal Sender As Object, ByVal e As String)<br>...<br>RaiseEvent ereignis(Me, "Hallo") | public delegate void Ereignistyp(<br>    object sender, string e);<br><br>public event Ereignistyp ereignis;<br>...<br>ereignis(this, "Hallo"); |

## 将事件与事件处理程序连接

| VB | C# |
|---|---|
| Private WithEvents kunde As CKunde<br>kunde = New CKunde<br><br>AddHandler kunde.ereignis, _<br>    AddressOf Me.ereignisHandler<br>... | private CKunde kunde;<br>kunde = new CKunde();<br><br>kunde.ereignis += this.ereignishandler;<br>... |

| VB | C# |
|---|---|
| Private Sub ereignishandler(_ ByVal sender As Object, ByVal e As String) ... End Sub | private void ereignishandler( object sender, string e) { ... } |

注意：VB 中常用的（静态）通过 Handles 子句分配事件处理程序的方式在 C# 中不可能。

## R8 将字符串复制到数组中以及反之

有各种各样的理由要将字符串“拆解”并将其组件存储在数组中（公式解析器、编译器、搜索功能……）。本配方展示了操作方法，同时也可能是实例方法和类方法协同工作的一个好示例（Split 和 Join）。

### 界面

为了直观地演示工作原理，我们在左侧的文本框中显示字符串内容，在右侧的列表框中显示数组内容。三个单选按钮用于设置所需的分隔符（换行符、空格或逗号）。下图显示了运行时视图。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_57_0.png)

### 源代码

```
public partial class Form1 : Form
{
    ...
}
```

分隔符决定字符串的分割方式：

```
private Char tz;
```

一个动态数组将作为字符串组件的容器：

```
private String[] A;
```

为了让你免去手动输入示例文本的麻烦：

```
private void Form1_Load(object sender, EventArgs e)
{
    textBox1.Text = "Alle Vögel sind schon da, alle Vögel alle ";
    textBox1.Text += "Welch ein Singen, Musiziern, ";
    textBox1.Text = "Pfeifen, Zwitschern, Tirrililililn";
}
```

要将字符串复制到数组中，将执行字符串的 Split 方法，并将分隔符作为参数传递给它。返回值是填充后的数组。

```
private void button1_Click(object sender, EventArgs e)
{
    string s = textBox1.Text;
}
```

选择分隔符（仅取第一个字符）：

```
if (radioButton1.Checked) tz = Convert.ToChar(Environment.NewLine.Remove(0,1));
if (radioButton2.Checked) tz = Convert.ToChar(" ");
if (radioButton3.Checked) tz = Convert.ToChar(".");
textBox1.Text = "";
```

此处执行分割：

```
A = s.Split(tz);
```

显示数组内容仅供我们参考：

```
listBox1.Items.Clear();
for (int i = 0; i < A.Length; i++)
    listBox1.Items.Add(A[i]);
```

显示数组大小也仅是为了满足我们的好奇心：

```
label1.Text = "A(" + A.Length.ToString() + ")";
```

使用字符串类的（静态）Join 方法将数组转换回字符串是一件简单的事情。传递参数是分隔符和填充后的数组。返回值是组合后的字符串：

```
private void button2_Click(object sender, EventArgs e)
{
 listBox1.Items.Clear();
 string s = String.Join(textBox1.Text, A);
 textBox1.Text = s;
}
...
```

### 测试

使用不同的分隔符将字符串来回复制（参见上述运行时视图）。

## R9 将字节数组转换为字符串

例如，如果你有一个包含八个字段的字节数组，并希望将前五个字段复制到第一个字符串，将其余字段复制到第二个字符串，那么作为初学者你可能会不知所措。作为“正确”的程序员，你自然会想办法。秉持“只要能运行就好”的信条，你自然会使用你熟知的基本字符串函数找到一个解决方案。

只有当你对 .NET Framework 的庞大类库有所了解时，你或许会想到更优雅的解决方案，并且知道 Encoding 类提供了方法，可借助这些方法将 Unicode 字符的数组和字符串直接转换为针对特定目标代码页编码的字节数组。

本配方通过对比两种变体，提供了良好的比较机会。

### 界面

两个按钮和两个标签足以进行测试（参见运行时图）。

### 源代码

```
public partial class Form1 : Form
{
 ...
```

源是一个填充好的字节数组，对应字符 A、B、C、D、E、F、G、H：

```
private byte[] ba = new byte[] {65, 66, 67, 68, 69, 70, 71, 72};
```

目标是两个字符串，分别用于复制数组的前五个元素和最后三个元素：

```
private string s1, s2;
```

我们先从笨拙的解决方案开始，在其中我们使用 for 循环将每个字节从数组中复制出来，通过显式类型转换将其转换为 char 数据类型，并添加到结果字符串中：

```
private void button1_Click(object sender, System.EventArgs e)
{
    for (int i = 0; i < 4; i++)
    {
        s1 += (char) ba[i];        // 5 Zeichen ab Position 0
        for (int i = 5; i < 7; i++) // 3 Zeichen ab Position 5
        s2 += (char) ba[i];
    }
    label1.Text = s1 + Environment.NewLine + s2;
}
```

现在是简单的解决方案，只需一条语句即可使用 GetString 方法解码字节数组：

```
private void button2_Click(object sender, System.EventArgs e)
{
    s1 = System.Text.Encoding.Default.GetString(ba, 0, 5); // 5 Zeichen ab Position 0
    s2 = System.Text.Encoding.Default.GetString(ba, 5, 3); // 3 Zeichen ab Position 5
    label1.Text = s1 + Environment.NewLine + s2;
}
```

### 测试

从字节数组生成的字符串将在右侧显示。如所见，两种变体得出相同的结果。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_60_0.png)

## R10 在数组中使用结构变量

这个初学者配方直观地展示了如何创建结构变量数组并访问它。目标是一个小型人事管理系统，我们希望在其中存储最多十个人的数据。

