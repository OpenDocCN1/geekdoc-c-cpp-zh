
ETO_OPAQUE: 在这种情况下，由 SetBkColor() 设置的颜色将用于填充矩形。
ETO_CLIPPED: 仅会使用先前由 SetBkColor() 指定的颜色来突出显示文本。

lpRect 是将在文本后绘制的 RECT 或 CRect 矩形。
lpszString 值是要绘制的文本。
nCount 是 lpszString 的字符数。
lpDxWidths 参数是一个整数数组，指定每两个字符之间将使用的空格数量。除非您知道自己在做什么，否则请将此参数设置为 0，在这种情况下，将使用用于分隔字符的常规空格。

示例如下：

```cpp
void CExoView::OnDraw(CDC* pDC)
{
	CDC* pDoc = GetDocument();
	ASSERT_VALID(pDoc);

	pDC->SetTextColor(RGB(25, 55, 200));
	pDC->SetBkColor(RGB(128, 255, 255));
	pDC->ExtTextOut(50, 42, ETO_OPAQUE, CRect(20, 288, 128, 42), "Johnny Carson", 13, NULL);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_204_0.png)

## 7.3 位图

### 7.3.1 简介

位图是一系列按地图排列的点（位），当组合在一起时，它们会生成一张图片，该图片可以写入、从中复制、重新排列、更改、操作或作为计算机文件存储。位图用于在图形应用程序、文字处理器、数据库文件或观众演示文稿中显示图片。为了在显示器或打印机等设备上显示其产品，位图持有一些属性并遵循一组规则。

根据位图可以显示的颜色数量，位图有多种类型。首先，位图可以是单色的，在这种情况下每个像素对应 1 位。位图也可以是彩色的。位图可以显示的颜色数量等于 2 的位/像素次方。例如，一个简单的位图仅使用 4 位/像素或 4 bpp，只能处理 2^4 = 16 种颜色。一个需要 8 bpp 的更高级位图可以处理 2^8 = 256 种颜色。位图分为两类，用于控制其在设备上显示的可用性。

设备无关位图 (DIB) 是设计为可加载到任何应用程序或在任何设备上显示并产生相同视觉效果的位图。为了实现这一点，此类位图包含一个颜色表，用于描述在显示位图时位图的颜色应如何应用于像素。DIB 的特性由 BITMAPINFO 结构定义。

设备相关位图 (DDB) 是根据 BITMAP 结构的尺寸创建的位图。

### 7.3.2 位图创建

与其他 GDI 工具不同，创建位图通常涉及更多步骤。例如，您可能希望创建一个位图以在窗口上显示。您可以创建另一个位图来绘制几何区域，在这种情况下，位图将用作画笔。

在将位图作为 GDI 对象创建之前，您首先应该有一个位图。您可以通过定义无符号十六进制数组来实现这一点。此类位图可用于画笔。

要创建和操作位图，MFC 库提供了 CBitmap 类。此类的使用取决于您想要创建的位图类型以及您想如何使用该位图。使用位图的一种方法是在窗口上显示图片。为此，您必须首先有一个图片资源。虽然内置于 Microsoft Visual C++ 的图像编辑器旨在帮助处理常规应用程序资源，但它在处理显示超过 16 种颜色的位图时存在问题。所采用的补救措施是导入您想要使用的位图。一旦您的位图准备就绪，请调用 CBitmap::LoadBitmap() 方法。其语法为：

```cpp
BOOL LoadBitmap(UINT nIDResource);
BOOL LoadBitmap(LPCTSTR lpszResourceName);
```

第一个版本将您想要使用的位图的标识符作为参数。如果位图按其名称识别，您可以使用此方法的第二个版本并提供 lpszResourceName 参数。

在选择新创建的位图对象之前，请分配一块计算机内存来保存位图，然后可以将其复制到实际设备。此工作可由 CDC::CreateCompatibleDC() 方法处理。其语法为：

```cpp
virtual BOOL CreateCompatibleDC(CDC* pDC);
```

此方法采用设备上下文的指针。如果成功，它返回 TRUE 或非零值。如果不成功，它返回 FALSE 或 0。

### 实用学习：加载位图

- 1. 启动新项目并将其命名为 Bitmap1
- 2. 将其创建为基于 CView 的单文档应用程序
- 3. 在类视图中，展开所有内容并访问 CMainFrame::PreCreateWindow() 方法
- 4. 将其代码更改如下：

```cpp
BOOL CMainFrame::PreCreateWindow(CREATESTRUCT& cs)
{
    if( !CFrameWnd::PreCreateWindow(cs) )
        return FALSE;

    // The new width of the window's frame
    cs.cx = 480;
    // The new height of the window's frame
    cs.cy = 490;
    // Remove the Untitled thing
    cs.style &= ~FWS_ADDTOTITLE;

    return TRUE;
}
```

- 5. 在资源视图中，显示字符串表并将 IDR_MAINFRAME Caption 更改为 **电话上的女士\n\nBitmap1\n\nBitmap1.Document\n\n位图文档**
- 6. 右键单击任何文件夹并单击 Import...
- 7. 在 Import Resource 对话框中，将 Files of Type 更改为 All Files，并在 Look In 组合框中将文件夹更改为存放本书随附练习的文件夹。
- 8. 选择 lady.bmp

![](img/8d750926e7c1e0d6ded8725292a4384d_206_0.png)

- 9. 单击 Import。位图导入后，您可能会收到一个消息框，单击 OK
- 10. 右键单击新的 IDB_BITMAP1 资源并单击 Properties

- 11. 将其 ID 更改为 IDB_LADY
- 12. 为 CBitmap1View 类添加 WM_PAINT 消息的消息处理程序，并按如下方式实现：

```cpp
void CBitmap1View::OnPaint()
{
    CPaintDC dc(this); // device context for painting

    // TODO: Add your message handler code here
    CBitmap BmpLady;
    CDC MemDCLady;

    // Load the bitmap from the resource
    BmpLady.LoadBitmap(IDB_LADY);
    // Create a memory device compatible with the above CPaintDC variable
    MemDCLady.CreateCompatibleDC(&dc);
    // Select the new bitmap
    CBitmap *BmpPrevious = MemDCLady.SelectObject(&BmpLady);

    // Copy the bits from the memory DC into the current dc
    dc.BitBlt(20, 10, 436, 364, &MemDCLady, 0, 0, SRCCOPY);

    // Restore the old bitmap
    dc.SelectObject(&BmpPrevious);
    // Do not call CView::OnPaint() for painting messages
}
```

- 13. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_207_0.png)

- 14. 返回 MSVC

## 7.4 字体

### 7.4.1 简介

字体是一组可以在设备上下文中绘制以生成消息的符号。字体由艺术家设计，但通常遵循特定模式。例如，为生成英语中可读符号而设计的字体必须由一组预定且商定的符号设计。这些英语符号被分组为一个称为英文字母表的实体。在设计此类字体时，创建的符号必须符合该语言。这也意味着一种字体可能与另一种字体有显著差异，字体不一定是一系列可读符号。

就像计算机中的其他一切一样，字体必须有一个名称。为了适应视觉需求，字体设计为可以采用不同的大小。

### 7.4.2 字体选择

在使用字体在设备上绘制文本之前，字体必须已安装。Microsoft Windows 在安装期间会安装许多字体。为了处理其各种任务，操作系统使用一种称为系统字体的特定字体。这是用于显示应用程序中菜单项和其他资源标签的字体。如果您想在应用程序中使用不同的字体来绘制文本，则必须选择它。

选择字体（以及从现在起我们将使用的任何其他 GDI 对象）相当于指定要使用的 GDI 对象的特性。为此，您必须首先创建对象，除非它已存在。要选择对象，请将其作为指针传递给 CDC::SelectObject() 方法。例如，要选择字体，您将使用的语法是：

```cpp
virtual CFont* SelectObject(CFont* pFont);
```

此方法将您想要使用的字体 pFont 作为参数。它返回先前选择的字体的指针。如果在选择字体时出现问题，该方法返回 NULL。如您所见，您必须首先有一个要选择的字体。

### 7.4.3 字体创建

字体作为 CFont 类的变量创建（当然，您也可以使用 Win32 API 的 HFONT 类）。CFont 类基于 CGdiObject。要声明 CFont 变量，可以使用此类的默认构造函数。这可以轻松地按如下方式完成：

```cpp
CFont NewFont;
```

声明 CFont 变量后，必须对其进行初始化。这可以通过调用 Create 成员函数之一来完成。创建字体的最简单技术是使用 CreatePointFont() 方法。其语法为：

```cpp
BOOL CreatePointFont(int nPointSize, LPCTSTR lpszFaceName, CDC* pDC = NULL);
```

nPointSize 是字体的高度。它作为 1/10 的倍数提供。
