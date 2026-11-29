
using System.Drawing; // 用于图形操作

首先需要添加一些全局变量：

```csharp
private Graphics g = null; // Graphics-Objekt für PaintBox
private byte[] BA = null; // Puffer-Array für die Pegelwerte
private float ymax, // Breite des Diagramms (Pixel)
    y0, // y-Koordinate der Diagramm-Mittellinie (Pixel)
    v; // Streckungsfaktor der Amplitude
private int i = 0; // Zähler für Timer-Ticks ab Start
private DateTime tStart; // Startzeit der Aufnahme
private int msec = 0; // seit Start abgelaufene Zeit in Millisekunden
```

电平查询应每10 ms进行一次，要记录的图表长度为1分钟：

```csharp
private const int iv = 10; // Timer-Intervall (ms)
private const int tmax = 60000; // Länge der Zeitachse (ms)
```

## 初始化全局变量：

```csharp
private void Form1_Load(object sender, EventArgs e)
{
    ...
    g = pictureBox1.CreateGraphics();
    iv = Timer1.Interval; // Voreinstellung 10ms
```

所需缓冲数组的大小由上述常量得出：

```csharp
BA = new Byte[tmax * iv]; // 6000 gespeicherte Werte (ca. 60sek)
```

## 图表尺寸：

```csharp
xmax = pictureBox1.Width;
y0 = pictureBox1.Height / 2;
```

MCI提供的最大电平为127。由于在满幅时不希望完全达到PaintBox的上边缘或下边缘，我们在拉伸因子中预留了一小部分余量：

```csharp
v = y0 / 140;
...
}
```

## 在按钮的Click事件处理程序中添加：

```csharp
private void button1_Click(object sender, EventArgs e)
{
    if (button1.Text == "START")
    {
        ...
```

点击START后，开始新的录制，即分配开始时间，重置计数器并删除旧图表：

```csharp
tStart = DateTime.Now;
i = 0;
pictureBox1.Refresh();
}
... 
}
```

在计时器间隔为10ms且有6000次循环的情况下，结束时间通常明显长于预期的60秒¹。如果要添加自开始以来经过秒数的精确显示，则无法避免使用TimeSpan对象。

图形的构建与电平查询同步进行。因此，现有的计时器Tick事件处理程序应按如下方式补充：

```csharp
private void timer1_Tick(object sender, EventArgs e)
{
... 
}
```

以下代码行不是错误，因为在声音录制进行时，按钮的标签为STOPP：

```csharp
if (button1.Text == "STOP")
{
TimeSpan ts = new TimeSpan(DateTime.Now.Ticks - tStart.Ticks);
int sec = Convert.ToInt32(ts.TotalSeconds);
}
```

显示经过的时间（秒）：

```csharp
label1.Text = sec.ToString();
```

60秒时的中止标准：

```csharp
if (sec == tmax / 1000)
{
}
```

最后保存：

```csharp
saveFile();
button1.Text = "START";
return;
}
```

为了能够精确计算x坐标，分辨率至少必须在毫秒级：

```csharp
msec = Convert.ToInt32(ts.TotalMilliseconds);
float x = msec * xmax / tmax;
```

## 将电平写入图表：

```csharp
g.DrawLine(new Pen(Color.Red, 0.1F), x, y0 - level * v, x, y0 + level * v);
```

## 将电平保存到缓冲数组：

```csharp
BA[i] = level;
...
}
```

这样一来，窗体被遮挡后图表就不会永久消失，必须在PaintBox的Paint事件处理程序中完全重新绘制：

```csharp
private void pictureBox1_Paint(object sender, PaintEventArgs e)
{
    Graphics g = e.Graphics;
    ...
}
```

位置i处两个存储值之间的间距：

```csharp
float dx = xmax / tmax * msec / 1;
```

缓冲存储器将被读取并显示直到位置i：

```csharp
for (int j = 0; j < i; j++)
    g.DrawLine(new Pen(Color.Red, 0.1F), j*dx, y0 - BA[j] * v, j*dx, y0 + BA[j] * v);
}
```

## 测试

现在你可以在声音录制过程中直接“实时”观察连续的电平变化。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_648_0.png)

在STOPP时，或60秒后，文件Test.wav将自动保存到项目目录中。

## R201 通过MCI播放声音和视频文件

在Windows Forms应用程序中播放声音和视频，已经有一些现成的.NET或ActiveX控件（SoundPlayer, WindowsMediaPlayer, ...）。

但如果你想实现个性化需求，例如自定义用户界面，或者只是想尝试各种命令，可以直接调用MCI接口。

然而，它不是.NET的一部分，而是属于Windows的基本组成部分（自3.1版起），即，必须导入外部库`winmm.dll`。

通过简单的命令（`Open`, `Play`, ...），你可以访问所有存在MCI驱动程序的可用多媒体设备。

本示例通过一个针对各种格式（Wave, MP3, Midi, AVI, WMV, MPEG等）声音和视频文件的简单“自制”播放器来演示这一点。

## 界面

打开一个新的Windows Forms应用程序，使用四个`Button`、两个`TrackBar`以及各一个`Label`、`OpenFileDialog`、`Timer`和`StatusStrip`来设计`Form1`的界面。将`Form1`的`TopMost`属性设置为`True`。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_649_0.png)

## 类C_MCI

我们将对MCI接口的访问封装在一个单独的类`C_MCI`中，该类通过菜单`Projekt`/`Klasse hinzufügen...`生成：

```csharp
...
using System.IO;
using System.Text;
```

不要忘记为对Windows API的（非托管）访问导入以下命名空间：

```csharp
using System.Runtime.InteropServices;
```

```csharp
namespace MCIPlayer
{
    public class C_MCI
```

```csharp
{

```

所需的两个MCI函数是文件`winmm.dll`的一部分。在此，（可选）`CharSet`参数定义了根据目标操作系统自动传递字符串（封送处理）。

```csharp
[DllImport("winmm.dll", CharSet = CharSet.Auto)]
```

函数`mciSendString`是程序的核心，它将我们的命令发送到MCI接口：

```csharp
private static extern int mciSendString(string lpstrCommand,
StringBuilder lpstrReturnString,
int ureturnlength, IntPtr hwndCallback);
```

MCI函数`mciGetErrorString`为特定错误代码返回错误文本：

```csharp
[DllImport("winmm.dll", CharSet = CharSet.Auto)]
private static extern int mciGetErrorString(int dwError,
StringBuilder lpstrBuffer, int ulength);
```

特定的MCI设备在命令行链中通过一个可自由定义的别名标识：

```csharp
private string alias = "mciAlias";
```

一个私有状态变量指示所访问的MCI设备是否已打开：

```csharp
private bool isOpen = false;
```

读取访问：

```csharp
public bool isOpen
{
 get
 {
 return this.isOpen;
 }
 }
```

通过函数`getMciError`，我们封装了对API函数`mciGetErrorString`的调用，从而为错误代码获取相应的错误文本：

```csharp
public string getMciError(int errCode)
{
 StringBuilder errMsg = new StringBuilder(255);
 if (mciGetErrorString(errCode, errMsg, errMsg.Capacity) == 0)
 return "MCI-Fehler " + errCode;
 else
 return errMsg.ToString();
 }
```

一切始于打开多媒体文件的命令：

```csharp
public void Open(string filename)
{

```

在此之前，我们先关闭可能之前打开的文件：

```csharp
if (this.isOpen) this.Close();
```

现在检查传递的多媒体文件是否确实存在：

```csharp
if (File.Exists(filename) == false)
{
MessageBox.Show("Die Datei " + filename + " ist nicht vorhanden!", "Fehler",
MessageBoxButtons.OK, MessageBoxIcon.Error);
}
```

现在我们来看最重要的参数，即MCI命令字符串。它由用空格分隔的单个命令组成。但是，由于文件路径也可能包含空格，这常常导致难以捉摸的错误。因此，我们必须将文件名放在双引号中，即某种意义上实现“字符串中的字符串”，为此必须通过在前面加上反斜杠（`\`）来“转义”引号。

打开文件的完整MCI命令字符串由Open命令、文件名、媒体类型和别名组成：

```csharp
string mciStr = "open \"" + filename + "\" type mpegvideo alias " + this.alias;
```

现在可以打开MCI设备了：

```csharp
int res = mciSendString(mciStr, null, 0, IntPtr.Zero);
```

为了简单起见，这里使用消息框进行错误显示，但也可以定义自己的错误类并抛出异常（throw MCI_Exception）：

```csharp
if (res != 0)
{
MessageBox.Show(getMciError(res),
"MCI-Fehler beim Öffnen des Geräts ('Open'-Befehl)",
MessageBoxButtons.OK, MessageBoxIcon.Error);
}
```

> 注意：类似的错误处理已在所有MCI调用中实现，但出于空间原因，以下部分省略了（参见图书示例文件）。

将位置指定的时间格式设置为毫秒：

```csharp
res = mciSendString("set " + this.alias + " time format ms", null, 0, IntPtr.Zero);
```

我们的多媒体文件已打开：

```csharp
this.isOpen = true;
}
```
