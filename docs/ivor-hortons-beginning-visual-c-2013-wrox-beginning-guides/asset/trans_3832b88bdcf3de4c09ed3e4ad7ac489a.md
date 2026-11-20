
(续)

| 成员 | 用途 |
| :--- | :--- |
| m_rectDraw | 定义页面在逻辑坐标中可用区域的 CRect 对象。 |
| m_strPageDesc | 包含框架在打印预览期间用于显示页码的格式字符串的 CString 对象。 |

CPrintInfo 对象具有下表所示的公共成员函数。

| 函数 | 说明 |
| :--- | :--- |
| SetMinPage( UINT nMinPage ) | 参数指定文档的第一页页码。无返回值。 |
| SetMaxPage( UINT nMaxPage ) | 参数指定文档的最后一页页码。无返回值。 |
| GetMinPage() const | 以 UINT 类型返回文档的第一页页码。 |
| GetMaxPage() const | 以 UINT 类型返回文档的最后一页页码。 |
| GetFromPage() const | 以 UINT 类型返回要打印的文档的第一页页码。该值通过打印对话框设置。 |
| GetToPage() const | 以 UINT 类型返回要打印的文档的最后一页页码。该值通过打印对话框设置。 |

当打印包含多页的文档时，您需要计算文档将占用多少打印页，并将此信息存储在 CPrintInfo 对象中，以便框架可用。您在当前视图的 OnPreparePrinting() 成员的自定义版本中执行此操作。

页码以 UINT 类型存储。要设置文档的第一页页码，请为 CPrintInfo 对象调用 SetMinPage() 函数，该函数将页码作为参数接受。无返回值。要设置最后一页的页码，请调用 SetMaxPage()。如果您稍后想检索这些值，请为 CPrintInfo 对象调用 GetMinPage() 和 GetMaxPage() 函数。

您提供的页码存储在 CPrintInfo 对象的 m_pPD 成员所指向的 CPrintDialog 对象中，并在从菜单中选择 File ➤ Print... 时在弹出的对话框中显示。然后用户可以指定要打印的第一页和最后一页的页码。您可以通过调用 CPrintInfo 对象的 GetFromPage() 和 GetToPage() 成员来检索用户输入的页码。在每种情况下，返回的值均为 UINT 类型。对话框会自动验证要打印的第一页和最后一页的页码是否在您通过指定文档的最小页和最大页所提供的范围内。

您现在知道可以在视图类中实现哪些函数来自行管理打印，而框架完成大部分工作。您还知道通过传递给与打印相关的函数的 CPrintInfo 对象可以获得哪些信息。通过为 Sketcher 文档实现基本的多页打印功能，您将对打印的详细机制有更清晰的理解。

## 实现多页打印

当 Sketcher 的映射模式设置为 MM_ANISOTROPIC 时，元素和视图范围的度量单位为英寸的百分之一。由于尺寸单位是固定的物理度量，理想情况下，您希望以实际大小打印对象。

当文档大小指定为 3000 x 3000 单位时，您可以创建最大 30 英寸见方的文档，如果填满整个区域，这将跨越相当多张纸。与典型文本文档相比，计算打印草图所需的页数需要多花一点精力，因为在大多数情况下，您需要一个二维页数组来打印完整的草图文档。

为避免问题过于复杂，我们假设您在普通纸张（A4 尺寸或 8 1/2 x 11 英寸）上打印，并且使用纵向方向（即长边垂直）。无论哪种纸张尺寸，您都将在纸张中央部分打印文档，该部分尺寸为 7.5 英寸 x 10 英寸。基于这些假设，您无需担心实际纸张尺寸；只需将文档切分为 750 x 1000 单位的块，其中一个单位为 0.01 英寸。对于大于一页的文档，您将如图 17-6 所示的示例中那样划分文档。

![](img/a15a882028969bf2beb78a417e3d0eec_854_0.png)

图 17-6

如您所见，页码按行编号，因此在此示例中，页码 1 到 4 在第一行，页码 5 到 8 在第二行。

### 获取文档的总体大小

要确定特定文档占用多少页，您需要知道草图的大小，为此，您需要文档中囊括所有内容的矩形。您可以通过向文档类 CSketchDoc 添加函数 GetDocExtent() 来轻松实现此操作。将以下声明添加到 CSketchDoc 的公共接口中：

```
CRect GetDocExtent() const; // Get the bounding rectangle for the whole document
```

实现起来并不困难。其代码如下：

```
// Get the rectangle enclosing the entire document
CRect CSketchDoc::GetDocExtent() const
{
    if(m_Sketch.empty())
        return CRect( {0,0,1,1} ); // Check for empty sketch
    CRect docExtent( m_Sketch.front()->GetEnclosingRect() ); // Initial doc extent
    for(auto pElement : m_Sketch)
        docExtent.UnionRect( docExtent, pElement->GetEnclosingRect() );
    docExtent.NormalizeRect();
    return docExtent;
}
```

您可以将此函数定义添加到 SketchDoc.cpp 文件中。

如果草图为空，则返回一个非常小的 CRect 对象。文档范围的初始大小是囊括列表中第一个元素的矩形。然后该过程遍历文档中的每个元素，获取每个元素的边界矩形并将其与 docExtent 合并。CRect 类的 UnionRect() 成员计算包含作为参数传递的两个矩形的最小矩形，并将该值存储在调用该函数的 CRect 对象中。因此，docExtent 的大小会不断增加，直到包含所有元素。

### 存储打印数据

视图类中的 OnPreparePrinting() 函数由应用程序框架调用，以便您初始化文档的打印过程。所需的基本初始化是提供有关文档中有多少页的信息，这是打印对话框将显示的信息。您还应存储文档所需页面的相关信息，以便在打印过程中涉及的其他视图函数中稍后使用。您可以在视图类的 OnPreparePrinting() 成员中创建您自己的类类型的对象来存储此信息，并将对象的指针存储在框架提供的 CPrintInfo 对象中。我主要采用这种方法是为了向您展示此机制的工作原理；在许多情况下，您会发现直接将数据存储在视图对象中更简单。

您需要存储文档宽度方向的页数 m_nWidths 和文档长度方向的页行数 m_nLengths。您还需要将囊括文档数据的矩形的左上角存储为 CPoint 对象 m_DocRefPoint，因为按页码计算要打印的页面位置时需要用到它。您可以将文档的文件名存储在 CString 对象 m_DocTitle 中，以便将其作为标题添加到每个页面。记录页面内可打印区域的大小也很有用。用于容纳这些内容的类定义如下：

```cpp
#pragma once

class CPrintData
{
public:
   UINT printWidth {1000};    // Printable page width - units 0.01 inches
   UINT printLength {1000};   // Printable page length - units 0.01 inches
   UINT m_nWidths;            // Page count for the width of the document
   UINT m_nLengths;           // Page count for the length of the document
   CPoint m_DocRefPoint;      // Top-left corner of the document contents
   CString m_DocTitle;        // The name of the document
};
```

类定义为可打印区域指定了默认值，该区域对应于四周带有半英寸边距的 A4 页面。您可以根据自己的环境更改此设置，当然，也可以在 CPrintData 对象中以编程方式更改这些值。

当然，您可以为该类定义构造函数，并在其中初始化 printWidth 和 printLength 的值。但是，所有数据成员都是公共的，因此您始终可以直接设置它们的值。CPrintData 类只是用于封装与打印过程相关的数据项的载体，因此没有必要使其复杂化。为成员指定默认值省去了编写构造函数的需要，从而简化了类定义。

您可以通过在“解决方案资源管理器”窗格中右键单击“头文件”文件夹，然后从弹出菜单中选择“添加 ➤ 新建项”，向项目中添加名为 PrintData.h 的新头文件。现在您可以在新文件中输入类定义。您不需要为该类创建实现文件。由于该类的对象仅将暂时使用，因此不需要以 CObject 作为基类，也不需要考虑其他复杂问题。

打印过程从对 OnPreparePrinting() 的调用开始，因此我将接下来探讨如何实现它。

### 准备打印

应用程序向导已将 OnPreparePrinting()、OnBeginPrinting() 和 OnEndPrinting() 的版本添加到 CSketchView。为 OnPreparePrinting() 提供的基础代码在返回语句中调用 DoPreparePrinting()，如您所见：

```cpp
BOOL CSketchView::OnPreparePrinting(CPrintInfo* pInfo)
{
   // default preparation
   return DoPreparePrinting(pInfo);
}
```
