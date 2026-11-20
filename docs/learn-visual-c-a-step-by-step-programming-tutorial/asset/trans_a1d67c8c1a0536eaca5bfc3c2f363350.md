

```
(e.MarginBounds.X + 0.5 * e.MarginBounds.Width), y); y += (int) (2 *
printFont.GetHeight());
printFont = new Font("Arial", 14, FontStyle.Regular); iEnd = countriesPerPage *
pageNumber;
if (iEnd > numberCountries)
{
iEnd = numberCountries;
lastPage = true;
}
for (i = countriesPerPage * (pageNumber - 1); i < iEnd; i++) {
e.Graphics.DrawString(country[i], printFont, Brushes.Black, e.MarginBounds.X,
y); e.Graphics.DrawString(capital[i], printFont, Brushes.Black, (int) (e.MarginBounds.X + 0.5
* e.MarginBounds.Width), y); y += (int) (printFont.GetHeight());
}
pageNumber++;
e.HasMorePages = true;
}
else
{
// on last page draw map and a rectangle around map region // maintain original
width/height ratio
ratio = ((float) myImage.Width / myImage.Height);
e.Graphics.DrawImage(myImage, e.MarginBounds.Left, e.MarginBounds.Top,
e.MarginBounds.Width, (int) (e.MarginBounds.Height / ratio));
e.Graphics.DrawRectangle(Pens.Black, e.MarginBounds.Left, e.MarginBounds.Top,
e.MarginBounds.Width, (int) (e.MarginBounds.Height / ratio)); e.HasMorePages = false;
pageNumber = 1;
lastPage = false;
}
}
```

- 9. 保存您的项目（保存在 LearnVCS\VCS Code\Class 10 文件夹中的 Example 10-6 文件夹里）。

运行应用程序。尝试预览功能（单击“预览”），看看它显示得多么漂亮：

| 国家 | 首都 |
| --- | --- |
| Afghanistan | Kabul |
| Albania | Tirane |
| Algeria | Algiers |
| Australia | Canberra |
| Austria | Vienna |
| Bangladesh | Dhaka |
| Belgium | Brussels |
| Bulgaria | Sofia |
| Burma | Rangoon |
| Cambodia | Phnom Penh |
| Canada | Ottawa |
| Czechoslovakia | Prague |
| Denmark | Copenhagen |
| Egypt | Cairo |
| Finland | Helsinki |
| France | Paris |
| Germany | Bonn |
| Greece | Athens |
| Hungary | Budapest |
| Iceland | Reykjavik |
| India | New Delhi |
| Indonesia | Jakarta |
| Iran | Tehran |
| Iraq | Baghdad |
| Israel | Dublin |

打印的文档。这是第一页：

地图在最后一页：

![](img/da3db8c23c9184c7b36b2733f0aad18a_1137_0.png)

如果需要，通过单击 **打印** 在打印机上打印文档。

## 使用 Windows API

Windows 应用程序编程接口（API）包含数百个函数（通常用 C 和 C++ 等语言编写）。几乎每个 Windows 应用程序都使用这些函数来执行显示窗口、文件操作、打印机控制、菜单和对话框、多媒体、字符串操作、图形以及内存管理等功能。我们可以在 Visual C# 应用程序中使用这些函数，完成通过其他任何方法都无法实现的任务。在这里，我们将探讨如何使用此类函数进行计时。您可以自行查找对您的应用程序有用的其他函数。请参考众多 API 参考资料（基于文本或基于 Web）以获取可用函数的信息。要使用任何 Windows API 函数，您需要在代码顶部添加以下 using 语句：using System.Runtime.InteropServices;

在使用 API 函数之前，必须在 Visual C# 代码中对其进行声明——这会让 Visual C# 知道您正在使用此类函数。声明语句与代码窗口中的窗体级变量放在一起。声明语句会告知您的程序要使用哪个 DLL、API 函数的名称，以及它所接受的参数的数量、顺序和类型。这类似于 C/C++ 语言中的函数原型。对于 API 函数 (APIFcn)，语法为：[DllImport(DLLname)] public static extern type APIFcn(argument list)；其中 DLLname 是指定包含该方法的 DLL（动态链接库）文件名称的字符串，而 type 是返回值类型。

声明后，使用 API 函数与在 Visual C# 中使用常规方法并无太大区别。只需确保按正确顺序传递正确数量和正确类型的参数即可。对于我们的示例 (APIFcn)，正确语法为：returnValue = APIFcn(arguments)；

参数列表采用通常的语法：

type argument1, type argument2, ...

使用 API 函数时，参数列表必须正确，包括数量、类型和顺序。如果列表不正确，可能会发生非常严重的问题。我们在使用 Visual C# 中的内置方法和常规方法时也需要同样小心；不过，错误的后果通常不那么严重。

而且，声明语句必须正确。关于 Windows API 的众多书籍以及几个互联网网站都能找到正确的格式。我们将只使用一个 API 函数。我们会提供正确的声明语句。您可能想使用的其他 API 函数的声明语句，随相应 API 函数的文档一起提供。

使用 Windows API 是要付出代价的。一旦您离开 Visual C# 环境的保护（使用 API 时必须如此），您就得去挑衅和戏弄那可怕的常规保护故障 (GPF) 怪物，它可能会让您的整个计算机系统戛然而止！所以，请小心。

如果不必使用 API 函数，就不要使用。

最后，在测试任何 API 调用之前，请务必、务必、务必保存您的 Visual C# 应用程序。大量优秀代码都因 GPF 而付诸东流——它们非常难以恢复。有时，可靠的电源开关是唯一的恢复机制。

### 使用 Windows API 进行计时

在应用程序中，您通常需要某种计时方法。您可能想知道某个例程执行需要多长时间，以便进行性能评估。您可能需要为参加在线测验的学生计时。您可能想要进行“实时”模拟，其中计算机产生真实世界的结果。体育模拟和赛车游戏就是此类模拟的示例。或者，您可能想要构建一个屏幕时钟。所有这些示例都需要计算经过时间的能力。根据您所需的精度，Visual C# 应用程序中有不同的方法来计算经过时间。

Visual C# 提供了一些用于计算时间的方法。我们在第一章中介绍过一种方法——Now 方法。Now 方法以 DateTime 数据类型返回当前日期和时间。时间以小时、分钟和秒给出。因此，经过时间可以以一秒的分辨率计算。这种分辨率对于屏幕时钟来说足够，但对于给游泳运动员计时 50 米自由泳则不太有用。

许多计算需要毫秒（1/1000 秒）分辨率。为了获得这种分辨率，我们转向 Windows API 和 GetTickCount 函数。该函数返回一个 int 数据类型，表示自打开计算机以来经过的毫秒数。GetTickCount 的声明语句为：[DllImport("kernel32.dll")]

```
public static extern int GetTickCount();
```

请注意，没有参数。

GetTickCount（以及 Visual C# 的 Now 函数）几乎总是用于计算经过时间（或两个时间之间的差值）。GetTickCount 返回的实际值本身并不有趣。您可能只在需要知道计算机已运行多长时间时才会使用它。计算经过时间（以毫秒为单位）的用法语法如下：

```
int startTime;
int elapsedTime;
.
startTime = GetTickCount();
.
[Do some stuff here]
.
elapsedTime = GetTickCount() - startTime;
```

## 示例 10-7

### 秒表应用程序（重访）

- 1. 还记得在 Class 1 中我们构建第一个 Visual C# 应用程序（一个秒表）吗？该秒表提供一秒钟分辨率的计时。我们将在此修改该示例，使用 GetTickCount 进行计时。这将使我们获得 1/1000 秒以内的分辨率。加载很久很久以前的 Example 1-3（保存在 LearnVCS\VCS Code\Class 1 文件夹的 Example 1-3 文件夹中）。

- 2. 在代码窗口顶部添加此声明：using System.Runtime.InteropServices;

- 3. 从这些笔记中复制 GetTickCount 声明语句并粘贴到代码窗口。请记住，此声明应放在与窗体级变量相同的区域。另外，将所有时间更改为 double 数据类型（时间将以小数形式打印）。此代码为（新增和/或修改的代码已着色）：

```
double startTime;
double endTime;
double elapsedTime;
[DllImport("kernel32.dll")]
public static extern int GetTickCount();
```

- 4. 修改 btnStart Click 过程（着色部分）：private void btnStart_Click(object sender, EventArgs e) {

```
// Establish and print starting time
startTime = GetTickCount() / 1000.0;
txtStart.Text = String.Format("{0:f3}", startTime);
txtEnd.Text = "";
txtElapsed.Text = "";
}
```

- 5. 修改 btnEnd Click 过程（着色部分）：private void btnEnd_Click(object sender, EventArgs e) {

```
// Find the ending time, compute the elapsed time
// Put both values in text boxes
endTime = GetTickCount() / 1000.0;
elapsedTime = endTime - startTime;
txtEnd.Text = String.Format("{0:f3}", endTime);
txtElapsed.Text = String.Format("{0:f3}", elapsedTime);
}
```

