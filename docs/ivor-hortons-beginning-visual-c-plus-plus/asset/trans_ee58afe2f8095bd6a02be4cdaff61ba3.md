

从第二个参数名称中删除注释分隔符（/* */）；否则，你的函数将无法编译。默认实现会注释掉参数名称，因为你在代码中可能不需要引用它们。由于你使用了 pInfo 参数，必须取消对它的注释；否则，编译器会将其报告为未定义。

你不需要在 Sketcher 程序的 OnBeginPrinting() 函数中添加任何内容，但如果在整个打印过程中需要 GDI 资源（例如笔），则需要添加代码来分配这些资源。随后，你会在 OnEndPrinting() 的清理过程中删除这些资源。

## 准备设备上下文

目前，Sketcher 程序调用 OnPrepareDC()，它将映射模式设置为 MM_ANISOTROPIC 以考虑缩放因子。你必须进行一些额外更改，以便在打印时正确准备设备上下文：

```
void CSketchView::OnPrepareDC(CDC* pDC, CPrintInfo* pInfo)
{
   int scale = m_Scale;
   if(pDC->IsPrinting())
      scale = 1;          // If we are printing, set scale to 1

   CScrollView::OnPrepareDC(pDC, pInfo);
   CSketchDoc* pDoc = GetDocument();
   pDC->SetMapMode(MM_ANISOTROPIC);        // Set the map mode
   CSize DocSize = pDoc->GetDocSize();     // Get the document size
   pDC->SetWindowExt(DocSize);             // Now set the window extent

   // Get the number of pixels per inch in x and y
   int xLogPixels = pDC->GetDeviceCaps(LOGPIXELSX);
   int yLogPixels = pDC->GetDeviceCaps(LOGPIXELSY);

   // Calculate the viewport extent in x and y
   int xExtent = (DocSize.cx*scale*xLogPixels)/100;
   int yExtent = (DocSize.cy*scale*yLogPixels)/100;

   pDC->SetViewportExt(xExtent, yExtent);  // Set viewport extent
}
```

框架会为打印机和屏幕输出调用此函数。打印时，你应确保使用比例 1 来设置从逻辑坐标到设备坐标的映射。如果保持原样，输出将按当前视图比例进行，但你在计算所需页数以及设置每页原点时，需要考虑比例。

你可以通过调用当前 CDC 对象的 IsPrinting() 成员来确定是否拥有打印机设备上下文，如果正在打印，则返回 TRUE。当你拥有打印机设备上下文时，所需做的就是将比例设置为 1。当然，你必须更改下方使用比例值的语句，使其使用局部变量 scale 而不是视图的 m_Scale 成员。使用参数 LOGPIXELSX 和 LOGPIXELSY 调用 GetDeviceCaps() 返回的值，在打印时分别返回打印机在 x 和 y 方向上的每英寸逻辑点数，在绘制到屏幕时返回显示器的等效值，因此这会自动调整视口范围以适应输出目标设备。

## 打印文档

你可以在 `OnPrint()` 函数中将数据写入打印机设备上下文。该函数为每页要打印的内容调用一次。你需要使用类的 `Properties` 窗口为 `CSketchView` 添加此函数的重写。从重写列表中选择 `OnPrint`，然后在右侧列中单击 `<Add> OnPrint`。

你可以从 `CPrintInfo` 对象的 `m_nCurPage` 成员获取当前页码，并使用该值计算文档中与当前页左上角对应的位置坐标。最好通过示例来理解此方法，因此假设你正在打印八页文档的第七页，如图 19-7 所示。

![](img/285328c3dc38864544b261ce1963585c_1191_0.png)

你可以通过将页码减 1，然后对文档打印区域宽度所需的页宽数量取余数，来获取页面水平位置的索引。将结果乘以 `printWidth`，即可得到页面左上角相对于文档元素外接矩形左上角的 x 坐标。同样，你可以通过将当前页码减 1 后除以文档水平宽度所需的页宽数量，来确定文档垂直位置的索引。将余数乘以 `printLength`，即可得到页面左上角的相对 y 坐标。你可以用以下语句表达这一点：

```
CPrintData* p = static_cast<CPrintData*>(pInfo->m_lpUserData);
int xOrg = p->m_DocRefPoint.x + p->printWidth*
    (pInfo->m_nCurPage - 1) % (p->m_nWidths);
int yOrg = p->m_DocRefPoint.y + p->printLength*
    (pInfo->m_nCurPage - 1) / (p->m_nWidths);
```

在每页顶部打印文档文件名，或许在底部打印页号，这会很好，但你要确保不会在文件名和页号上打印文档数据。你还希望将打印区域居中于页面。你可以在打印文件名*之后*移动打印机设备上下文中坐标系统的原点来实现这一点。如图 19-8 所示。

![](img/285328c3dc38864544b261ce1963585c_1192_0.png)

图 19-8 说明了设备上下文中的打印页面区域与文档数据参考框架中要打印的页面之间的对应关系。请记住，这些是逻辑坐标——即 Sketcher 中 MM_LOENGLISH 的等效值——因此 y 从顶部到底部越来越负。页面显示了从页面原点到你要打印页面的 printWidth 乘以 printLength 区域的偏移量表达式。你希望在页面上显示的虚线区域内打印文档信息，因此你需要将文档中的 xOrg, yOrg 点映射到打印页面上显示的位置，该位置相对于页面原点偏移了 xOffset 和 yOffset 的偏移量值。

默认情况下，用于定义文档元素的坐标系统中的原点映射到设备上下文的原点，但你可以更改这一点。CDC 对象提供 SetWindowOrg() 以实现此目的。这使你能够定义文档逻辑坐标系统中你希望与设备上下文原点对应的点。将 SetWindowOrg() 函数返回的旧原点保存为 CPoint 对象非常重要。在完成当前页面绘制后，必须恢复旧原点；否则，在打印下一页时，CPrintInfo 对象的 m_rectDraw 成员将无法正确设置。

你希望映射到页面原点的文档中的点的坐标为 xOrg-xOffset,yOrg-yOffset。这可能不容易直观理解，但请记住，通过设置窗口原点，你正在定义映射到视口原点的点。仔细想想，你应该能看出，文档中的 xOrg, yOrg 点就是你希望它在页面上所在的位置。

打印文档页面的完整代码如下：

```cpp
// Print a page of the document
void CSketchView::OnPrint(CDC* pDC, CPrintInfo* pInfo)
{
    CPrintData* p = static_cast<CPrintData*>(pInfo->m_lpUserData);
    // Output the document file name
    pDC->SetTextAlign(TA_CENTER);
    // Center the following text
    CString str;
    str.Format(_T("%s Page %u"), pInfo->m_nCurPage);
    pDC->TextOut(pInfo->m_rectDraw.right/2, pInfo->m_rectDraw.top-20, str);
    pDC->SetTextAlign(TA_LEFT);
    // Left justify text
    // Calculate the origin point for the current page
    int xOrg = p->m_DocRefPoint.x +
    p->printWidth*((pInfo->m_nCurPage - 1)%(p->m_nWidths));
    int yOrg = p->m_DocRefPoint.y +
    p->printLength*((pInfo->m_nCurPage - 1)/(p->m_nWidths));
    // Calculate offsets to center drawing area on page as positive values
    int xOffset = (pInfo->m_rectDraw.right - p->printWidth)/2;
    int yOffset = (pInfo->m_rectDraw.bottom - p->printLength)/2;
    // Change window origin to correspond to current page & save old origin
    CPoint OldOrg = pDC->SetWindowOrg(xOrg-xOffset, yOrg-yOffset);
    // Define a clip rectangle the size of the printed area
}
```

