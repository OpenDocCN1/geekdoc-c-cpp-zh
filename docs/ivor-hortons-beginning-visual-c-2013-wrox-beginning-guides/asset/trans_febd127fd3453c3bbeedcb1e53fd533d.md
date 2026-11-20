

DoPreparePrinting() 函数使用 CPrintInfo 对象中定义的要打印的页数信息显示“打印”对话框。只要有可能，你都应该在此次调用发生之前计算要打印的页数，并将其存储在 CPrintInfo 对象中。当然，在许多情况下，在执行此操作之前，你可能需要来自打印机设备上下文的信息——例如，当打印的文档页数会受到所用字体大小的影响时——在这种情况下，在调用 DoPreparePrinting() 之前无法获取页数。在这种情况下，你可以在 OnBeginPrinting() 成员中计算页数，该成员接收设备上下文指针作为参数。该函数由框架在 OnPreparePrinting() 之后调用，因此“打印”对话框中输入的信息可用。这意味着你还可以考虑用户在“打印”对话框中选择的纸张大小。

假设页面大小足以容纳用于绘制文档数据的 7.5 英寸 x 10 英寸区域，你可以在 OnPreparePrinting() 中计算页数。实现此目的的代码如下：

```cpp
BOOL CSketchView::OnPreparePrinting(CPrintInfo* pInfo)
{
    CPrintData* printData {new CPrintData}; // Create a print data object
    CSketchDoc* pDoc {GetDocument()}; // Get a document pointer
    CRect docExtent {pDoc->GetDocExtent()}; // Get the whole document area

    printData->m_DocRefPoint = docExtent.TopLeft(); // Save the whole reference point
    printData->m_DocTitle = pDoc->GetTitle(); // Save the document filename

    // Calculate how many printed page widths are required
    // to accommodate the width of the document
    printData->m_nWidths = static_cast<UINT>(ceil(
        static_cast<double>(docExtent.Width())/printData->printWidth));

    // Calculate how many printed page lengths are required
    // to accommodate the document length
    printData->m_nLengths = static_cast<UINT>(
        ceil(static_cast<double>(docExtent.Height())/printData->printLength));

    // Set the first page number as 1 and
    // set the last page number as the total number of pages
    pInfo->SetMinPage(1);
    pInfo->SetMaxPage(printData->m_nWidths*printData->m_nLengths);
    pInfo->m_pUserData = printData; // Store address of PrintData object

    return DoPreparePrinting(pInfo);
}
```

你首先在堆上创建一个 CPrintData 对象，并将其地址局部存储在指针中。获取文档指针后，通过调用之前在本章中添加到文档类的 GetDocExtent() 函数，获取围绕文档中所有元素的矩形。然后，你将该矩形的角存储在 CPrintData 对象的 m_DocRefPoint 成员中，并将包含文档的文件名放入 m_DocTitle。

接下来的两行代码计算文档宽度方向上的页数，以及覆盖长度所需的页数。覆盖宽度的页数是通过将文档宽度除以页面打印区域的宽度，并使用 cmath 头文件中声明的 ceil() 函数向上取整到下一个最高整数来计算的。例如，ceil(2.1) 返回 3.0，ceil(2.9) 也返回 3.0，而 ceil(-2.1) 返回 -2.0。与计算文档宽度方向页数的类似计算可得出覆盖长度的页数。这两个值的乘积即为要打印的总页数，这也是你将提供给最大页号的值。最后一步是将 CPrintData 对象的地址存储在 pInfo 对象的 m_pUserData 成员中。

别忘了在 SketcherView.cpp 文件中为 PrintData.h 添加 #include 预处理指令。

## 打印后的清理工作

由于你在堆上创建了 CPrintData 对象，因此必须确保在使用完它后将其删除。你可以通过向 OnEndPrinting() 函数添加代码来实现这一点：

```cpp
void CSketcherView::OnEndPrinting(CDC* /*pDC*/, CPrintInfo* pInfo)
{
  // Delete our print data object
  delete static_cast<CPrintData*>(pInfo->m_pUserData);
}
```

在 Sketcher 程序中，这就是此函数所需的全部内容，但在某些情况下，你可能需要做更多工作。你的一次性最终清理应在此处完成。确保从第二个参数名中删除注释分隔符（/* */）；否则，你的函数将无法编译。默认实现会注释掉参数名，因为你在代码中可能不需要引用它们。由于你使用了 pInfo 参数，必须取消对它的注释；否则，编译器会将其报告为未定义。你不需要向 Sketcher 程序的 OnBeginPrinting() 函数添加任何内容，但如果在整个打印过程中需要 GDI 资源（例如画笔），则需要添加代码来分配这些资源。然后，你将在 OnEndPrinting() 的清理过程中删除这些资源。

## 准备设备上下文

目前，Sketcher 为视图对象调用 OnPrepareDC()，该函数将映射模式设置为 MM_ANISOTROPIC 以考虑缩放因子。你必须进行一些额外更改，以便在打印时正确准备设备上下文：

```cpp
void CSketcherView::OnPrepareDC(CDC* pDC, CPrintInfo* pInfo)
{
  CSketchView::OnPrepareDC(pDC, pInfo);
  CSketcherDoc* pDoc = GetDocument();
  pDC->SetMapMode(MM_ANISOTROPIC); // Set the map mode
  CSize DocSize {pDoc->GetDocSize()}; // Get the document size
  pDC->SetWindowExt(DocSize); // Now set the window extent

  // Get the number of pixels per inch in x and y
  int XlogPixels {pDC->GetDeviceCaps(LOGPIXELSX)};
  int YlogPixels {pDC->GetDeviceCaps(LOGPIXELSY)};

  // Calculate the viewport extent in x and y
  int scale {pDC->IsPrinting() ? 1 : m_Scale}; // If we are printing, use scale 1
  int XExtent {(DocSize.cx*scale*XlogPixels)/100};
  int YExtent {(DocSize.cy*scale*YlogPixels)/100};
  pDC->SetViewportExt(XExtent, YExtent); // Set viewport extent
}
```

该函数由框架用于向打印机和屏幕输出。打印时，你应确保使用比例 1 来设置从逻辑坐标到设备坐标的映射。如果一切保持不变，输出将按当前视图比例进行，但在计算所需页数以及设置每页原点时，你需要考虑比例。

你通过调用当前 CDC 对象的 IsPrinting() 成员来确定是否拥有打印机设备上下文，如果正在打印，则该成员返回 TRUE。当拥有打印机设备上下文时，你将比例设置为 1。当然，你必须更改计算视口范围的语句，以使用局部变量 scale 而不是视图的 m_Scale 成员。

## 打印文档

你在 OnPrint() 函数中将数据写入打印机设备上下文。该函数为每页调用一次。你需要使用类的“属性”窗口为 CSketchView 添加此函数的重写。从重写列表中选择 OnPrint，然后在右侧列中单击“添加 > OnPrint”。

你可以从传递给该函数的 CPrintInfo 对象的 m_nCurPage 成员中获取要打印的页号。然后，你可以使用此值计算文档中与当前页左上角对应的点的坐标。理解此方法的最佳方式是通过示例，因此请想象你正在打印 8 页文档的第 7 页，如图 17-7 所示。

![](img/a15a882028969bf2beb78a417e3d0eec_859_0.png)

请记住，这些坐标是逻辑坐标，x 从左到右为正，y 从上到下越来越负。你可以通过将页号减 1 并除以文档宽度所需的页宽数量后取余数，来获取页面水平位置的索引。将结果乘以 printWidth，即可得到页面左上角相对于文档元素围绕矩形左上角的 x 坐标。同样，你可以通过将当前页号减 1 后除以文档水平宽度所需的页宽数量，来确定文档垂直位置的索引。将结果乘以 printLength，即可得到页面左上角的相对 y 坐标。你可以用以下语句表达这一点：

```cpp
CPrintData* p = static_cast<CPrintData*>(pInfo->m_pUserData);
int xOrg = p->m_DocRefPoint.x = static_cast<int>(p->printWidth *
    ((pInfo->m_nCurPage - 1) % (p->m_nWidths)));
int yOrg = p->m_DocRefPoint.y = static_cast<int>(p->printLength *
    ((pInfo->m_nCurPage - 1) / (p->m_nWidths)));
```

在每页顶部打印文档文件名，或许在底部打印页号，这会很不错，但你要确保不会在文件名和页号上打印文档数据。你还希望将打印区域居中于页面。你可以在打印文件名后，移动打印机设备上下文中坐标系统的原点来实现这一点。图 17-8 对此进行了说明。

![](img/a15a882028969bf2beb78a417e3d0eec_860_0.png)

