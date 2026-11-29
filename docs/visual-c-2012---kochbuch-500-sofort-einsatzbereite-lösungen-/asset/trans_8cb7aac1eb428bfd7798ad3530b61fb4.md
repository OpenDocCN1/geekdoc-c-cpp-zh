

我们将通过 WinForms 编程中的两个示例来演示其用途，在其中我们将比较同步与异步的 Internet 访问。

> 注意：有关在商店应用中使用 async 和 await 的大量示例，请参见第 6 章。

## 界面

一个带有两个按钮、一个文本框和一个标签的表单——这足以进行一个小测试。

## 同步访问

WebRequest 是 .NET Framework 用于访问 Internet 上数据的请求/响应模型的抽象基类。应用程序可以使用它以与协议无关的方式从 Internet 请求数据。

```csharp
using System.Windows.Forms;
using System.Net;
using System.IO;
...
private void button1_Click(object sender, EventArgs e)
{
    var req = WebRequest.Create(textBox1.Text.Trim());
    var cont = new MemoryStream();
    using (var resp = req.GetResponse())
    {
        using (var respStream = resp.GetResponseStream())
        {
            respStream.CopyTo(cont);
        }
    }

    label.Text = cont.Length.ToString();
}
```

## 异步访问

添加以下命名空间：

```csharp
using System.Threading.Tasks;
...
private async void button1_Click(object sender, EventArgs e)
{
    var req = WebRequest.Create(textBox1.Text.Trim());
    var cont = new MemoryStream();
    Task<WebResponse> respTask = req.GetResponseAsync();
```

await 运算符应用于返回的 Task。它将控制权交还给 UI 线程，直到 Task 完成：

```csharp
using (var resp = await respTask)
{
    using (var respStream = resp.GetResponseStream())
    {
        Task copyTask = respStream.CopyToAsync(cont);
        await copyTask;
    }
}
label.Text = cont.Length.ToString();
```

## 测试

首先尝试对任意 Internet 资源进行经典的同步访问：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_141_0.png)

异步访问应当会导致完全相同的结果。与同步变体不同，它避免了表单的临时锁定，即，您可以在单击按钮后立即移动表单、进行输入等。

## 备注

- 虽然您也可以使用 BeginGetResponse 方法发送异步请求并达到相同的结果，但这将需要更高的编程工作量。

- 有关同步编程以及 async 和 await 运算符的最佳用法的更多信息，请参阅我们的 [Visual C# 2012 – 基础书]。

# R48 技巧与窍门

## 定义数字舍入

将 decimal 类型的值 0.000013 舍入为 0。

```csharp
if (d < 0.01M) d = 0;
```

## 测试字符串的最后一个字符

如果文件路径中不存在反斜杠，则将反斜杠 (\\) 附加到文件路径。

```csharp
if (!pfad.EndsWith(@"\\")) pfad += @"\\";
```

前置字符 @ 确保字符串中的反斜杠不会被解释为控制字符（转义序列）。

## 截断字符串的最后几个字符

移除末尾的一个字符：

```csharp
string st = "Hallo";
st = st.Remove(st.Length - 1, 1); // ergibt "Hall"
```

截断货币字符串中附加的欧元符号。

```csharp
string kostenS = "3.567,89 Euro";
decimal kosten = Convert.ToDecimal(kostenS.Remove(kostenS.Length - 5, 5));
```

或

```csharp
private string removelast(string s, int n)
{
    return s.Remove(s.Length - n, n);
}
```

## 从字符串中删除空格

使用命名空间 System.Text.RegularExpressions。

```csharp
string strVal = "Max und Moritz";
string strNEuVal = Regex.Replace(strVal, " ", "");
Response.Write(strNEuVal); // "MaxundMoritz"
```

## 显示当前时间

当前时间将显示在一个标签中。

```csharp
timer1.Enabled = true;
timer1.Interval = 1000;
...
private void timer1_Tick(object sender, System.EventArgs e)
{
    label1.Text = DateTime.Now.ToString("hh:mm:ss");
}
```

## 将时间从 String 类型转换为 DateTime 类型

例如，您有一个 INI 文件，其中包含一个时间（格式："21:00"），并希望以某种方式将此值“压缩”到 DateTime 类型中。

```csharp
string s = "21:00";
DateTime d = Convert.ToDateTime(s);
label1.Text = d.ToShortTimeString();    // 显示 "21:00"
```

## if 语句的简短替代方案

在计算 C# 代码时，您可能会不时遇到这样的结构：

```csharp
label1.Text = checkBox1.Checked ? "Ja" : "Mein";
```

这等同于：

```csharp
if (checkBox1.Checked) label1.Text = "Ja";
else label1.Text = "Mein";
```

在以下代码中，变量 i 根据布尔变量获得值 1 或 2：

```csharp
int i = checkBox1.Checked ? 1 : 2;
```

## OOP/组件

### R49 重载方法与重写方法

对于初学者来说，区分这两个名称相似的“方法类型”似乎相当困难，因此经常会出现混淆。首先需要指出，在两种情况下，都是指名称相同的方法，它们可以在程序中以多个版本和平共存。但共同点也仅此而已。

- 方法重载

在一个类中，如果两个或多个同名方法具有不同的签名（传递参数的顺序和数据类型），则可以无冲突地并存。不需要特殊标记。

- 方法重写

与重载不同，方法重写发生在继承层次结构中，即，在基类中定义为 virtual 的方法可以在子类中使用 override 进行重写（即，完全或部分替换）。签名保持不变。发生变化的是方法体，即实现。

在本示例中，我们将通过一个名为 Kunde 的类及其派生类 CPrivatKunde 的 addGuthaben 方法来演示差异。我们将以两个重载版本和一个重写版本来实现 addGuthaben 方法。

为了便于比较，所有三个方法版本都具有相同的目的，即增加私人客户的相同金额的余额。

### 界面

为了进行测试，我们需要一个带有三个按钮的表单（用于调用 addGuthaben 方法的不同版本）。此外，我们还需要一个用于显示结果的代表性标签（请参见以下运行时视图）。

### 源代码

为了使代码更易于理解，类 CKunde 和 CPrivatKunde 直接在 Form1 中实现。

```csharp
public partial class Form1 : Form
{
    ...
    public class CKunde
    {
```

每个客户都有一个净余额：

```csharp
public decimal guthaben;
```

第一个方法重载将净金额作为参数：

```csharp
public void addGuthaben(decimal netto)
{
    guthaben += netto;
}
```

第二个方法重载需要两个参数，即总金额和增值税：

```csharp
public void addGuthaben(decimal brutto, decimal mwst)
{
    guthaben += brutto / (1 + mwst);
}
```

该方法的第三个版本将客户余额增加 5 欧元，但它被声明为 virtual，因此可以（但不必）在派生类 CPrivatKunde 中被重写。

```csharp
public virtual void addGuthaben()
{
    guthaben += 5;
}
```

类 CPrivatKunde 继承自 CKunde 并重写（override）addGuthaben 方法：

```csharp
public class CPrivatKunde : CKunde
{
    public override void addGuthaben()
    {
```

首先调用基类的方法，该方法添加 5 欧元：

```csharp
base.addGuthaben();
```

再添加 5 欧元，这样余额总共增加 10 欧元：

```csharp
guthaben += 5;
```

要测试所有方法，首先创建一个私人客户：

```csharp
private CPrivatKunde kunde = new CPrivatKunde();
```

调用第一个方法重载，并将客户的净余额增加 10 欧元：

```csharp
private void button1_Click(object sender, EventArgs e)
{
  kunde.addGuthaben(18);
  label.Text = "Das Guthaben beträgt " + kunde.guthaben.ToString("c");
}
```

调用第二个方法重载（传递的总金额和增值税参数已选择，因此此处净余额也增加 10 欧元）：

```csharp
private void button2_Click(object sender, EventArgs e)
{
  kunde.addGuthaben(11.9m, 0.19m);
  label.Text = "Das Guthaben beträgt " + kunde.guthaben.ToString("c");
}
```

调用重写的方法版本：

```csharp
private void button3_Click(object sender, EventArgs e)
{
  kunde.addGuthaben();
  label.Text = "Das Guthaben beträgt " + kunde.guthaben.ToString("c");
}
```

### 测试

无论单击哪个按钮，余额都会以 10 欧元为步骤增加（请参见以下图示）。

