

![](img/6111abe16905abce988c6281cdf49178_871_0.png)

图 27.1 基于 MFC 的打印过程调用 CView 派生的成员函数（右侧带有注释）。（来自 Microsoft Developer Network Library Visual Studio 6.0。Microsoft® Visual Studio™ 6.0 开发系统，Microsoft Corporation，1998。）

## 表 27.1 打印循环中使用的函数描述

| Function | Description |
|---|---|
| 函数 | 描述 |
| OnPreparePrinting() | 重写以启用打印和打印预览，并调用 DoPreparePrinting() 传递 CPrintInfo *pInfo 参数 |
| DoPreparePrinting() | 调用以调出打印对话框并创建打印机设备上下文 |
| OnBeginPrinting() | 重写以分配 GDI 资源，例如打印所需的特定笔和字体。也可从此处调用 SetMaxPage() |
| OnPrepareDC() | 重写以调整设备上下文的属性。也可从此处调用 SetViewportOrg() |
| OnPrint() | 由框架调用以打印或预览文档的一页。默认实现调用 OnDraw() 成员函数 |
| OnDraw() | 由框架调用以执行屏幕显示、打印和打印预览，并在每种情况下传递不同的设备上下文 |
| OnEndPrinting() | 重写以释放可能在 OnBeginPrinting() 中分配的任何 GDI 资源 |

来源：Microsoft Developer Network Library Visual Studio 6.0，Microsoft® Visual Studio™ 6.0 开发系统，Microsoft Corporation，1998。

## 27.2 DiagramEng 项目的添加内容

当前 DiagramEng 应用程序的状态允许用户对在调色板上绘制的图表进行打印和打印预览，但比例大幅缩小。之所以如此，是因为屏幕设备为 96 像素/英寸，而打印机设备为 600 点/英寸，因此，由于打印机相对于屏幕的分辨率较高，图表被压缩。为纠正此问题，使用了 Gregory [1] 和 Kruglinski 等人 [2] 的工作来定义一种映射模式，以在打印或打印预览前缩放/放大图表，并向三个关键的打印/打印预览中心函数添加功能：OnBeginPrinting()、OnPrepareDC() 和 OnDraw()。此外，此处添加了一个新函数 DetermineDiagramCoordinateExtrema()，用于获取绘制模型中点的极端 x 和 y 笛卡尔坐标，然后用于设置打印用途的最大页码（SetMaxPage()）。以下各部分涵盖了实现正确打印和打印预览功能所需的所有材料：（1）映射模式，（2）OnBeginPrinting()，（3）OnPrepareDC()，和（4）增强 OnDraw()。

## 27.3 映射模式

根据参考文献 [3]，映射模式定义了用于将页面空间单位转换为设备空间单位的度量单位，并定义了设备 x 和 y 轴的方向。使用 SetMapMode() 函数设置指定设备上下文的映射模式。在讨论将文档相关信息转换到设备上下文时，常用两种坐标系：逻辑坐标系可被视为文档的坐标系，设备坐标系可被视为设备上下文的坐标系，例如屏幕或打印机。表 27.2 显示了可使用的各种映射模式，其中一个逻辑单位转换为指定的设备比例。

例如，默认映射模式是 MM_TEXT，它将一个单位映射为一个设备像素。因此，如果要绘制一个 200 逻辑单位的正方形矩形，它在屏幕上将显示为 200 设备像素的正方形。此外，如果屏幕上有 96 像素/英寸，那么 200 设备像素的正方形在屏幕上将显示为 2.08 英寸的正方形。如果选择 MM_LOENGLISH 映射模式，则一个单位映射为 0.01 英寸。因此，如果需要 200 逻辑单位的正方形，它在屏幕上将显示为 2 英寸的正方形。

DiagramEng 应用程序使用了许多 MFC 提供的函数，特别是用于在屏幕上绘制图表实体，例如用于绘制线条/连接和矩形/块的函数，默认 MM_TEXT 映射模式与固有绘制功能一致，并使用分别向右和向下增加的 x 和 y 轴。但是，对于打印和打印预览，由于打印机设备的分辨率高于屏幕，需要一种替代的用户定义映射模式来设置变换的比例以及 x 和 y 坐标的正方向。此处使用 MM_ISOTROPIC 映射模式，因为它是唯一允许开发者保持坐标系正增加方向与已使用的固有 MFC 函数一致的映射模式；只需添加打印前图表的变换比例即可。

| Mapping Mode | Details |
| :--- | :--- |
| 映射模式 | 详细信息 |
| MM_ANISOTROPIC | 单位：应用程序指定 (x, y) 轴增加方向由应用程序指定 |
| MM_HIENGLISH | 单位：0.001 英寸 (x, y) 轴增加方向（向右，向上） |
| MM_HIMETRIC | 单位：0.01 毫米 (x, y) 轴增加方向（向右，向上） |
| MM_ISOTROPIC | 单位：应用程序指定 (x, y) 轴增加方向由应用程序指定 |
| MM_LOENGLISH | 单位：0.01 英寸 (x, y) 轴增加方向（向右，向上） |
| MM_LOMETRIC | 单位：0.1 毫米 (x, y) 轴增加方向（向右，向上） |
| MM_TEXT | 单位：设备像素 (x, y) 轴增加方向（向右，向下） |
| MM_TWIPS | 单位：1/1440 英寸 (x, y) 轴增加方向（向右，向上） |

来源：Microsoft Developer Network Library Visual Studio 6.0，Microsoft® Visual Studio™ 6.0 开发系统，Microsoft Corporation，1998。

### 27.3.1 坐标轴

坐标轴的正方向通过窗口（CRect）矩形和视口（CRect）矩形的组合来设置，并针对打印设备上下文对这些矩形调用 SetWindowOrg()、SetViewportOrg()、SetWindowExt() 和 SetViewportExt() 函数。MSDN 库帮助主题 [3] 指出，屏幕连同设备上下文视口定义了图形设备接口 (GDI) 如何将逻辑坐标系中的点映射到设备坐标系中的点，即如何将逻辑坐标转换为设备坐标。SetWindowOrg() 设置设备上下文的窗口原点，SetWindowExt() 设置与设备上下文关联的窗口的 x 和 y 范围，SetViewportExt() 设置设备上下文视口的 x 和 y 范围，SetViewportOrg() 设置设备上下文的视口原点 [3]。

以下将显示的窗口特定代码将添加到稍后讨论的 CDiagramExView::OnDraw() 函数中，并显示如何设置窗口矩形，使其左上角和右下角坐标分别为 (x1, y1) = (0, 0) 和 (x2, y2) = (1000, 1000)。

```
// Window Rectangle
int iWndRect_x1 = 0;    // x1 coord of window rectangle
int iWndRect_y1 = 0;    // y1 coord of window rectangle
int iWndRect_x2 = 1000; // x2 coord of window rectangle
int iWndRect_y2 = 1000; // y2 coord of window rectangle

CRect wndRect(iWndRect_x1, iWndRect_y1, iWndRect_x2, iWndRect_y2);
// (x1, y1, x2, y2)
pDC->SetWindowExt(wndRect.Size()); // set extent of Window rect
pDC->SetWindowOrg(wndRect.TopLeft()); // set origin of Window rect
```

视口特定代码也将添加到 OnDraw() 中，显示如何设置视口矩形；在此情况下，视口的 x 和 y 范围从窗口范围缩放，仅用于放大图表以进行打印和打印预览（缩放在 27.3.2 节中讨论）。对于简单的屏幕绘制，即不打印时（IsPrinting() 返回 FALSE），无需进行缩放。

```
// Viewport Rectangle
int iVptRectExt_x;    // x extent of viewport
int iVptRectExt_y;    // y extent of viewport
double scale = 1.0;   // scale of the transformation

CRect client;         // client rect
GetClientRect(&client); // get client rect
iVptRectExt_x = int(scale*(iWndRect_x2 - iWndRect_x1)); // x extent of viewport
iVptRectExt_y = int(scale*(iWndRect_y2 - iWndRect_y1)); // y extent of viewport
pDC->SetViewportExt(iVptRectExt_x, iVptRectExt_y); // set extent of viewport
pDC->SetViewportOrg(client.TopLeft()); // set origin of viewport
```

开发者应牢记绘图应放置在哪个象限。例如，如果在逻辑坐标系的正象限中绘制图表，其中 x 向右增加且 y 向下增加，那么语句 CRect wndRect(0, 0, 1000, 1000)（参数按顺序指定 CRect 对象的左、上、右、下位置，并使用 SetWindowExt(1000, 1000)）将使绘图在屏幕上与逻辑坐标系中完全相同地显示。但是，如果 CRect wndRect(-500, 500, 500, -500) 和

