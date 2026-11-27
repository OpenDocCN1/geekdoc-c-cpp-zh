

如果使用了 SetWindowExt(1000, -1000)，则绘图仍会出现在正象限中，但该象限将位于显示区域的左上角，即，y 轴将相对于 x 轴垂直翻转并向上增加。开发者应尝试各种值，以深入了解变换的方式。

## 27.3.2 变换的比例

窗口矩形与视口矩形之间（即逻辑坐标系与设备坐标系之间）的变换比例，由屏幕分辨率与打印设备（即打印机）分辨率之间的量级差异决定。在指针到类设备上下文（CDC *pDC）上调用 GetDeviceCaps() 函数，可以确定设备容量：如果在屏幕上显示，则调用 GetDeviceCaps(LOGPIXELSX) 将获取沿显示宽度方向每逻辑英寸的像素数 [3]；如果进行打印，则相同的调用将获取打印机设备每逻辑英寸的像素数。例如，对于屏幕设备，该调用可能返回 96 pixels/in.；然而，对于打印机，可能会返回 600 dots/in.。因此，变换的比例 s 确定如下：

s = \frac{x_p}{x_s} (27.1)

其中，x_p 和 x_s 分别是打印机和屏幕沿设备宽度方向每逻辑英寸的像素数。以下代码片段假设 x = 96 像素，并且缩放仅在打印时发生，此时对 IsPrinting() 的调用返回 TRUE。

```cpp
int iLogPixelsXPrinter; // number of dots per logical inch of the
int iLogPixelsXScreen; // number of pixels per logical inch of the
double scale; // scale of the transformation between the screen
// and printer
// If printing, adjust scale, otherwise, if drawing leave at 1.0.
if (pDC->IsPrinting())
{
    iLogPixelsXPrinter = pDC->GetDeviceCaps(LOGPIXELSX); // no. of dots
    // per logical inch of printer device
    iLogPixelsXScreen = 96; // default no. of pixels per logical inch of
    // the screen device
    scale = double(iLogPixelsXPrinter)/double(iLogPixelsXScreen); // scale
    // ratio
}
else
{
    scale = 1.0;
}
```

还可以将其他参数传递给 GetDeviceCaps() 函数以获取有关设备容量的信息；选项如表 27.3 所示。

如果开发者运行应用程序，并使用调试器或消息框显示在指针到 CDC（CDC *pDC）上调用的 GetDeviceCaps() 的返回值，使用表 27.3 中提供的参数，那么取决于应用程序是正在打印（IsPrinting() = TRUE）还是在没有打印的情况下仅进行绘图（IsPrinting() = FALSE），

| 参数 | 描述 |
| :--- | :--- |
| HORZRES | 显示宽度（像素） |
| VERTRES | 显示高度（像素） |
| HORZSIZE | 物理显示宽度（毫米，mm） |
| VERTSIZE | 物理显示高度（毫米，mm） |
| LOGPIXELSX | 沿显示宽度方向每逻辑英寸的像素数 |
| LOGPIXELSY | 沿显示高度方向每逻辑英寸的像素数 |

来源：Microsoft Developer Network Library Visual Studio 6.0，Microsoft® Visual Studio™ 6.0 开发系统，Microsoft Corporation，1998。

| 参数 | IsPrinting() = TRUE，打印机设备 | IsPrinting() = FALSE，屏幕设备 |
| :--- | :--- | :--- |
| HORZRES | 4760 像素 | 1280 像素 |
| VERTRES | 6779 像素 | 1024 像素 |
| HORZSIZE | 202 mm | 375 mm |
| VERTSIZE | 287 mm | 300 mm |
| LOGPIXELSX | 600 pixels/in. | 96 pixels/in. |
| LOGPIXELSY | 600 pixels/in. | 96 pixels/in. |

将返回与所传递设备上下文对应的不同值，如表 27.4 所示；当 IsPrinting() 为 TRUE 或 FALSE 时，分别使用打印机设备上下文或屏幕设备上下文。然后可以使用这些值进行缩放和设置视口原点（SetViewportOrg()），以便在打印时使用正确的图表比例并打印页面。

## 27.4 增强 CDiagramEngView OnBeginPrinting() 函数

OnBeginPrinting() 函数可用于在已知打印设备后设置要打印的最大页数。这涉及在打印时使用 GetDeviceCaps() 函数调用中的 VERTSIZE 参数确定打印机设备的页面高度 h（毫米），以及将显示在客户端窗口上的绘图的极限（x_e, y_e）坐标转换为通用毫米测量值，并用后者除以前者，即 y/h。如果在屏幕上绘制的图表宽度大于屏幕宽度，则还应使用 GetDeviceCaps() 调用中的 HORZSIZE 参数获取打印机设备的页面宽度 w（毫米）；宽度方向的页数则为 x/w。但是，由于使用的是整数参数，垂直和水平范围都需要额外增加一页。因此，要打印的总页数 n 为

n = (x_e / w + 1) (y_e / h + 1) (27.2)

目前，CDiagramEngView 类中的 OnBeginPrinting() 函数如下所示，其中参数“pDC”和“pInfo”已被注释掉，以防止因未使用而产生编译警告：“pDC”是指向当前设备上下文（CDC）的指针，“pInfo”是指向 CPrintInfo 对象的指针，该对象存储有关打印机或打印预览作业的信息，每次选择“打印”或“打印预览”命令时创建，并在命令完成时销毁 [3]。

```cpp
void CDiagramEngView::OnBeginPrinting(CDC* /*pDC*/, CPrintInfo* /*pInfo*/)
{
    // TODO: add extra initialization before printing
}
```

现在可以增强 OnBeginPrinting() 函数，通过对“pInfo”指向 CPrintInfo 的指针调用 SetMaxPage() 来设置要打印的最大页数，如下所示。

```cpp
void CDiagramEngView::OnBeginPrinting(CDC* pDC, CPrintInfo* pInfo)
{
    // TODO: add extra initialization before printing

    // DiagramEng (start)
    int numPages; // no. of pages
    int pageHeight; // page height of printer device (mm)
    int pageWidth; // page width of printer device (mm)
    double max_x; // extreme x posn (mm)
    double max_y; // extreme y posn (mm)
    CPoint ptMax; // pseudo extreme point on diagram (extreme
    coords may be from diff. elements)
    CDiagramEngDoc* pDoc = GetDocument();

    // Get page width and height
    pageHeight = pDC->GetDeviceCaps(VERTSIZE); // height of page in mm
    pageWidth = pDC->GetDeviceCaps(HORZSIZE); // width of page in mm

    // Get extreme coords from diagram entities and convert to mm. (96
    pixels = 1 inch = 25.4mm)
    ptMax = pDoc->GetSystemModel().DetermineDiagramCoordinateExtrema();
    max_x = 25.4*double(ptMax.x)/96.0;
    max_y = 25.4*double(ptMax.y)/96.0;

    // Calculate no. of pages
    m_inPagesWide = int(max_x/pageWidth) + 1;
    m_inPagesHigh = int(max_y/pageHeight) + 1;
    numPages = m_inPagesWide*m_inPagesHigh;

    // Set max page
    pInfo->SetMaxPage(numPages);
    // DiagramEng (end)
}
```

最初，通过对“pDC”指向 CDC 的指针（在此情况下为打印设备）分别使用 HORZSIZE 和 VERTSIZE 参数调用 GetDeviceCaps() 来获取毫米单位的页面宽度和高度。然后调用 DetermineDiagramCoordinateExtrema() 以检索图表实体（即块、连接头部或尾部点以及连接拐点）的最极端正坐标 (xe, ye)。然后将极端坐标转换为通用毫米测量值，

假设屏幕设备为 96 pixels/in.，并确定水平方向（“m_inPagesWide”）和垂直方向（“m_inPagesHigh”）的页数，并用于通过调用 SetMaxPage() 设置要打印的总页数（“m_numPages”，即公式 (27.2) 中的 n）。

开发者会注意到引入了两个新成员变量来记录水平和垂直方向的页数；这些变量稍后将在 OnPrepareDC() 函数中用于设置视口原点，以便可以查看或打印正确的页面。因此，向 CDiagramEngView 类添加两个新的私有整型成员变量，名称为 "m_inPagesWide" 和 "m_inPagesHigh"，分别用于记录要打印的水平和垂直页数。

确定坐标极值的新函数以如下方式添加到项目中。

- 1. 向 CSystemModel 类添加一个公共成员函数，原型为：CPoint CSystemModel::DetermineDiagramCoordinateExtrema(void)。
- 2. 按如下所示编辑该函数，以遍历块、连接和连接拐点列表，确定图表对象 CPoint 坐标极值。

```cpp
CPoint CSystemModel::DetermineDiagramCoordinateExtrema(void)
{
    int pt_rad = 5; // radius of a bend point (assume fixed and small)
    double blk_width; // block width
    double blk_height; // block height
    CPoint ptBend; // bend point
    CPoint ptBendPos; // block position
    CPoint ptHead; // connection head point
    CPoint ptMax; // pseudo extreme point (extreme coords may be
    // from diff. elements)
    CPoint ptTail; // connection tail point
    CPoint ptTemp; // temporary point
    list<CBlock*>::iterator it_blk; // block iterator
    list<CConnection*>::iterator it_con; // connection iterator
    list<CPoint>::iterator it_pt; // bend points iterator

    // Init extreme point to the origin.
    ptMax.x = 0;
    ptMax.y = 0;

    // ITERATE THROUGH BLOCK LIST
    for (it_blk = m_lstBlock.begin(); it_blk != m_lstBlock.end(); it_blk++)
    {
        ptBendPos = (*it_blk)->GetBlockPosition();
        blk_height = (*it_blk)->GetBlockShape().GetBlockHeight();
        blk_width = (*it_blk)->GetBlockShape().GetBlockWidth();
        ptTemp.x = ptBendPos.x + int(0.5*blk_width);
        ptTemp.y = ptBendPos.y + int(0.5*blk_height);
        if (ptTemp.x > ptMax.x)
        {
            ptMax.x = ptTemp.x;
        }
        if (ptTemp.y > ptMax.y)
        {
            ptMax.y = ptTemp.y;
        }
    }
}
```

