

```
[DllImport("gdi32.dll")]
private static extern int RemoveFontResource(string lpszFilename);
[DllImport("user32.dll")]
private static extern int SendMessage(int hWnd, int uMsg, int wParam, int lParam);
```

要在 .NET 应用程序中嵌入字体：

```
PrivateFontCollection myFonts = new PrivateFontCollection();
```

在构造函数中“初始化”新字体：

```
public Form1()
{

```

以下两行代码确保字体也可供其他 Windows 应用程序使用：

```
AddFontResource(Application.StartupPath + "\\FRAKTURN.TTF");
```

通过以下消息，通知所有应用程序字体发生了变化：

```
SendMessage(HWND_BROADCAST, WM_FONTCHANGE, 0, 0);
```

使用 AddFontFile 方法为我们的 .NET 应用程序加载字体：

```
myFonts.AddFontFile(Application.StartupPath + "\\FRAKTURN.TTF");
InitializeComponent();
}
```

```
private void Form1_Load(object sender, EventArgs e)
{
```

这里将新字体分配给 TextBox：

```
Font f = new Font(myFonts.Families[0], 20, FontStyle.Bold);
textBox1.Font = f;
}
```

关闭窗体时“释放”字体：

```
private void Form1_FormClosing(object sender, FormClosingEventArgs e)
{
RemoveFontResource(Application.StartupPath + "\\FRAKTURN.TTF");
SendMessage(HWND_BROADCAST, WM_FONTCHANGE, 0, 0);
}
}
```

### 测试

启动程序并在文本框中输入一些内容：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_728_0.png)

## R237 检测声卡

对于依赖声卡的多媒体程序，测试系统是否安装了声卡肯定很有用。

### 界面

只需要一个 Windows 窗体和一个用于显示的标签。

### 源代码

```
...
using System.Runtime.InteropServices;
public partial class Form1 : Form
{
API-Funktion einbinden:
[DllImport("winmm.dll")]
private static extern long waveOutGetNumDevs();
Die folgende Funktion gibt true zurück, wenn im System mindestens eine Soundkarte installiert ist:
private bool Soundkarte()
{
 return (waveOutGetNumDevs()>0); }
Die Verwendung der Funktion:
private void Form1_Load(object sender, EventArgs e)
{
 if (Soundkarte())
 label1.Text = "Soundkarte vorhanden";
 else
 label1.Text = "Keine Soundkarte";
}
```

### 测试

启动后，函数结果将立即显示：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_729_0.png)

## R238 获取进程和线程信息

这个稍微详尽一些的示例不仅演示了在 C# 中使用 Process 和 ProcessThread 对象，而且对开发者的日常使用也非常有帮助。

### 界面

我们需要两个 ListView 组件（View = Details）、两个标签和一个按钮（运行时视图请参见测试部分）。

### 源代码

```
using System.Diagnostics;

public partial class Form1 : Form
{
    ...

对 Process 类（System.Diagnostics 命名空间）的主引用：

private Process procObj = new Process();

构造函数代码中的一些补充：

public Form1()
{
    ...

    listView1.Columns.Add("Base Name", 110, HorizontalAlignment.Left);
    listView1.Columns.Add("Modules", 70, HorizontalAlignment.Right);
    listView1.Columns.Add("Full Path", 150, HorizontalAlignment.Left);
    listView1.Columns.Add("PID", 40, HorizontalAlignment.Right);
    listView1.Columns.Add("CPU Time", 70, HorizontalAlignment.Right);
    listView1.Columns.Add("Mem Usage", 80, HorizontalAlignment.Right);
    listView2.Columns.Add("Thread ID", 85, HorizontalAlignment.Right);
    listView2.Columns.Add("State", 106, HorizontalAlignment.Right);
    listView2.Columns.Add("WaitReason", 258, HorizontalAlignment.Left);
    listView2.Columns.Add("CPU Time", 70, HorizontalAlignment.Right);
```

调用我们的“主方法” `enumProcs`，我们将在后面实现：

```
this.enumProcs(); // nutzerdefinierte Methode
}
```

enumProcs 方法用于获取所有正在运行的进程：

```
public void enumProcs()
{
    ListViewItem lviItem;
    System.TimeSpan ts;
```

获取正在运行的进程并存储在数组中：

```
Process[] allProcs = Process.GetProcesses();
```

在 `listView1` 中输出所有进程及其描述：

```
for (int i = 0; i < allProcs.Length; i++)
{
    lviItem = this.listView1.Items.Add(allProcs[i].ProcessName);
```

将至少运行一个模块的进程与空闲进程分开：

```
try
{
    lviItem.SubItems.Add(allProcs[i].Modules.Count.ToString());
    lviItem.SubItems.Add(allProcs[i].MainModule.FileName);
}
catch
{
    lviItem.SubItems.Add("");
    lviItem.SubItems.Add("");
}
finally
{
    lviItem.SubItems.Add(allProcs[i].Id.ToString());
}
```

获取一个 TimeSpan 对象：

```
ts = allProcs[i].TotalProcessorTime;
```

格式化时间：

```
lviItem.SubItems.Add(String.Format("{0:00}", ts.TotalHours) + ":" +
    String.Format("{0:00}", ts.Minutes) + ":" +
    String.Format("{0:00}", ts.Seconds));
```

```
lviItem.SubItems.Add((allProcs[i].WorkingSet/1000).ToString() + "K");
label1.Text = "Prozesse: " + allProcs.Length.ToString();
}
}
```

此方法获取正在运行进程的所有线程：

```
public void EnumThreads(int ProcID)
{
    System.TimeSpan ts;
    ListViewItem lviem;
```

清除 ListView 内容：

```
listView2.Items.Clear();
```

引用进程（通过其 ID）：

```
Process aProc = Process.GetProcessById(ProcID);
try
{
```

显示线程数量：

```
label2.Text = "Threads: " + aProc.Threads.Count.ToString();
}
catch (Exception ex)
{
    MessageBox.Show(ex.Message);
}
```

遍历进程的所有线程：

```
foreach (ProcessThread aThread in aProc.Threads)
{
    lviem = listView2.Items.Add(aThread.Id.ToString());
    switch (aThread.ThreadState)
    {
        case ThreadState.Initialized:
            lviem.SubItems.Add("Initialized"); break;
        case ThreadState.Ready:
            lviem.SubItems.Add("Ready"); break;
        case ThreadState.Running:
            lviem.SubItems.Add("Running"); break;
        case ThreadState.Standby:
            lviem.SubItems.Add("Standby"); break;
        case ThreadState.Terminated:
            lviem.SubItems.Add("Terminated"); break;
        case ThreadState.Transition:
            lviem.SubItems.Add("In Transition"); break;
        case ThreadState.Unknown:
            lviem.SubItems.Add("Unknown"); break;
        case ThreadState.Wait:
            lviem.SubItems.Add("Waiting"); break;
    }
```

如果线程处于等待状态，应输出信息：

```
if (aThread.ThreadState == ThreadState.Wait)
    lviem.SubItems.Add(listReason(aThread.WaitReason));
else
    lviem.SubItems.Add("N/A");
```

获取 TimeSpan 对象并格式化时间：

```
ts = aThread.TotalProcessorTime;
lviem.SubItems.Add(String.Format("{0:00}:", ts.TotalHours) + "" +
    String.Format("{0:00}", ts.Minutes) + ":" + String.Format("{0:00}", ts.Seconds));
}
```

以下方法仅用于解码 ThreadWaitReason 枚举：

```
private string ListReason(System.Diagnostics.ThreadWaitReason waitingReason)
{
    string s = "";
    switch (waitingReason)
    {
        case ThreadWaitReason.EventPairHigh:
            s = "Waiting For Event Pair High"; break;
        case ThreadWaitReason.EventPairLow:
            s = "Waiting For Event Pair Low"; break;
        case ThreadWaitReason.ExecutionDelay:
            s = "Thread Wait For Execution Delay"; break;
        case ThreadWaitReason.Executive:
            s = "Thread Wait Delay"; break;
        case ThreadWaitReason.FreePage:
            s = "Waiting For Free Page"; break;
        case ThreadWaitReason.LpcReceive:
            s = "Waiting For A Local Proc. Call To Arrive"; break;
        case ThreadWaitReason.LpcReply:
            s = "Waiting For A Local Proc. Call"; break;
        case ThreadWaitReason.PageIn:
            s = "Waiting For Virtual Mem. Page To Arrive In Memory"; break;
        case ThreadWaitReason.PageOut:
            s = "Waiting For Virtual Mem. Page To Write To Disk"; break;
        case ThreadWaitReason.Suspended:
            s = "Execution Suspended"; break;
        case ThreadWaitReason.SystemAllocation:
            s = "Waiting For A System Allocation"; break;
        ...
        case ThreadWaitReason.VirtualMemory:
            s = "Waiting For Virtual Memory"; break;
        default: break;
    }
}

