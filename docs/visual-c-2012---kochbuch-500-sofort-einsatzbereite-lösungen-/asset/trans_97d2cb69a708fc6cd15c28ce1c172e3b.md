

## 源代码

注意：为了使组件的测试尽可能简单，我们将组件直接插入一个 Windows Forms 项目中。因此将生成一个 EXE，其中包含我们的组件和测试程序。如果您只想创建一个 DLL，请先生成一个“控件库”。后续步骤除了随后必要的组件安装外，没有区别。

虽然这是一个相对简单的组件，但源代码却变得相当庞大。

首先通过菜单项“项目|添加新项|自定义控件”创建一个空白框架（名称 = Anzeige）。

```
public class anzeige : System.Windows.Forms.Control
{
```

首先定义一些用于内部流程的私有变量：

```
private int FDigits, FValue;
private bool fOn;
private string FOnDisplay, FNewDisplay;
private System.ComponentModel.Container components;
private Image[] FBmp = new Image[11];
```

在图像数组 FBmp 中缓存程序资源中的位图。这样简化了调用并提高了执行速度。

在构造函数中，除了各种状态变量外，还设置了控件的默认大小。此外，我们从资源中加载位图：

```
public anzeige()
{
    SetStyle(ControlStyles.Opaque, true);
    SetStyle(ControlStyles.ResizeRedraw, true);
    FDigits = 10;
    FOn = true;
    FValue = 0;
    this.Height = 28;
    this.Width = FDigits * 14;
    for (int i = 0; i < 10; i++)
    {
        FBmp[i] = new Bitmap(System.Reflection.Assembly.GetExecutingAssembly().
        GetManifestResourceStream("Digitalanzeige." + i.ToString() + ".BMP"));
    }
    FBmp[10] = new Bitmap(System.Reflection.Assembly.GetExecutingAssembly().
    GetManifestResourceStream("Digitalanzeige.LEER.BMP"));
    FNewDisplay = " ";
    FOldDisplay = "################";
}
```

### 属性 Digits（设置位数）：

```
public int Digits
{
    get
    {
        return FDigits;
    }
    set
    {
        FDigits = value;
        this.Width = FDigits * 14;
        this.Height = 28;
        Invalidate();
    }
}
```

### 属性 DisplayOn：

```
public bool DisplayOn
{
    get
    {
        return FOn;
    }
    set
    {
        FOn = value;
        if (FOn)
```

这里生成一个用空格填充的字符串：

```
        FNewDisplay = String.Format("{0,10}", FValue);
    else
    {
        FNewDisplay = " ";
    }
    Invalidate();
}
```

### 设置显示值可通过属性 Value 实现：

```
public int Value
{
    get
    {
        return FValue;
    }
    set
    {
        FValue = value;
    }
}
```

这里也将整数值转换为一个用空格填充的字符串：

```
FNewDisplay = String.Format("{0,10}", FValue);
Invalidate();
}
}
```

对于遮挡后的刷新或首次显示，重写了 OnPaint 方法：

```
protected override void OnPaint(PaintEventArgs pe)
{
```

首先根据需要更正控件的高度或宽度（在调整大小后也会发生）

```
if (this.Height != 28) this.Height = 28;
if (this.Width != FDigits * 14) this.Width = FDigits * 14;
```

接下来处理各个数字的显示：

```
for (int i = 10-FDigits; i < 10; i++)
{
if (FOldDisplay[i] != FNewDisplay[i]) switch (FNewDisplay[i].ToString())
{
case "0" : pe.Graphics.DrawImageUnscaled(FBmp[0],14*(i-(10-FDigits)), 0);break;
case "1" : pe.Graphics.DrawImageUnscaled(FBmp[1],14*(i-(10-FDigits)), 0);break;
case "2" : pe.Graphics.DrawImageUnscaled(FBmp[2],14*(i-(10-FDigits)), 0);break;
case "7" : pe.Graphics.DrawImageUnscaled(FBmp[2],14*(i-(10-FDigits)), 0);break;
...
case "9" : pe.Graphics.DrawImageUnscaled(FBmp[9],14*(i-(10-FDigits)), 0);break;
}
}
FOldDisplay = FNewDisplay;
}
```

控件的源代码到此结束。

## 演示程序

这次的演示程序有些简单，但足以演示控件的功能。

如果需要（DLL 项目），请首先通过菜单项“工具/选择工具箱项...”将新的 .NET 组件插入工具箱，然后将其放置到窗体上。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_177_0.png)

为了让显示有所变化，我们使用定时器，循环递增 Anzeige1 和 Anzeige2 的 Value 属性值：

```
private void timer1_Tick(object sender, System.EventArgs e)
{
    anzeige1.Value++;
}
...
```

## 测试

图显示了运行时的结果：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_177_1.png)

## R57 通过卡牌游戏学习 OOP

以卡牌游戏为例，本示例将帮助您进一步夯实 OOP 基础。演示了如何通过构造函数生成存储在数组中的卡牌对象，并将其作为类 Spiel 的属性向外公开。

注意：理解本示例无需了解斯卡特牌规则。只需知道游戏由 32 张牌组成，每位三名玩家在开始时各发 10 张牌，剩余两张留在所谓的“底牌”中即可。

## 界面

图无需多言：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_178_0.png)

## 源代码

为每个类使用单独的类模块有助于清晰概览。但这次我们想展示，也可以将多个类共同实现在一个模块中，因此扩展已有的 Form1 模块。在 Form1 的类代码下方声明类 CKarte 和 CSpiel：

```
public class CKarte
{
    public string Farbe;
    public string Wert;
}
```

### 构造函数：

```
public CKarte(string f, string w)
{
    Farbe = f;
    Wert = w;
}
```

类 CSpiel 封装了 32 个 CKarte 类的实例：

```
public class CSpiel
{
}
```

### 属性 Karten（这是一个包含 32 张卡牌的数组）：

```
public CKarte[] Karten = new CKarte[32];
```

### 一个辅助方法用于简化卡牌生成：

```
private void createKarten(string farbe, int a)
{
 Karten[a] = new CKarte(farbe, "Sieben");
 Karten[a + 1] = new CKarte(farbe, "Acht");
 Karten[a + 2] = new CKarte(farbe, "Neun");
 Karten[a + 3] = new CKarte(farbe, "Zehn");
 Karten[a + 4] = new CKarte(farbe, "Bube");
 Karten[a + 5] = new CKarte(farbe, "Dame");
 Karten[a + 6] = new CKarte(farbe, "König");
 Karten[a + 7] = new CKarte(farbe, "As");
}
```

### 构造函数按顺序生成并填充所有 32 张卡牌：

```
public CSpiel()
{
 createKarten("Eichel", 0);
 createKarten("Grün", 8);
 createKarten("Rot", 16);
 createKarten("Schell", 24);
}
```

### 洗牌方法：

```
public void mischen()
{
}
```

### 卡牌交换的临时存储：

```
CKarte tmp;
```

### 随机数生成器：

```
Random rnd = new Random();
```

### 依次遍历所有卡牌：

```
for (int i = 0; i < Karten.Length; i++)
{
}
```

### 确定另一张卡牌的随机索引：

```
int z = rnd.Next(0, Karten.Length);
```

### 将随机卡牌与当前卡牌互换：

```
tmp = Karten[z];
Karten[z] = Karten[i];
Karten[i] = tmp;
}
```

注意：出于简单起见，卡牌数组的索引 0 未被使用。

### 接下来是 Form1 的类代码：

```
public partial class Form1 : Form
{
    ...
}
```

### 创建一个新的卡牌游戏：

```
CSpiel spiel = new CSpiel();
```

### 清除显示的辅助例程：

```
private void loeschen()
{
    listBox1.Items.Clear();
    listBox2.Items.Clear();
    listBox3.Items.Clear();
    listBox4.Items.Clear();
}
```

### 洗牌：

```
private void button1_Click(object sender, System.EventArgs e)
{
    loeschen();
    spiel.mischen();
}
```

### 发牌：

```
private void button2_Click(object sender, EventArgs e)
{
    loeschen();
}
```

### 穆勒的卡牌：

```
for (int i = 0; i < 10; i++)
    listBox1.Items.Add(spiel.Karten[i].Farbe + " " + spiel.Karten[i].Wert);
```

