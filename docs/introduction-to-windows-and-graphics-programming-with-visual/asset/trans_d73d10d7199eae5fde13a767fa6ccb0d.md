

## 类、对象与动画

在前面的章节中，我们已描述了编写 Windows 程序的基本策略，包括作为 Windows 编程一部分的众多 MFC 工具。当然，类和对象在此过程中起着主要作用，我们已将文档/视图类和其他标准 MFC 类作为程序不可或缺的一部分。此时，是时候考虑在 Windows 环境中创建和使用我们自己的类，并制定将类集成到有用程序中的策略了。

我们将首先开发自己的“点”类，用于非常基本的图形操作。然后，我们将该类添加到 MFC 应用程序中，并用于简单计算和图形显示。基于这个初始类，我们将方法扩展到二维形状类，以便方便地创建、移动和显示 2D 形状。然后，进一步发展“形状”类的概念，为圆形和矩形形状创建特定类。我们在动画程序中应用这些想法来演示其用法。一个行星模拟显示行星围绕太阳运行，月球围绕地球运行。一个机器人动画包括一个在运动周期中似乎张开和闭合的下颚。到本章结束时，你应该很好地理解在 Windows 环境中创建和使用自己的类的过程。你还将拥有一个用于显示和动画化二维对象的有用类和函数的小型库。

### 8.1 向 MFC 应用程序添加类

我们使用自定义类的第一个示例程序介绍了一个名为 C2DPoints 的二维点类。类声明如表 8.1 所示。类结构非常简单，成员变量 m_x 和 m_y 在第 04 行声明为双精度变量，第 06 行显示一个空构造函数。m_x 和 m_y 变量被设为双精度，因为 C2DPoints 类旨在用于后续图形操作，其中该精度水平很重要。空构造函数将有助于将类 C2DPoints 的点对象用作其他类的成员变量。在第 07 行，定义了成员函数 Adjust2DPoint 以设置 m_x 和 m_y 的值。第 08 行的函数 Show2DPoint 用作显示函数，用于显示 C2DPoints 对象对应于坐标 m_x 和 m_y 的像素。请注意，设备上下文指针被传递给 Show2DPoint，并用于 SetPixel 以访问适当的显示。

我们现在希望将 C2DPoints 类引入 MFC 应用程序。为了描述该过程，我们首先创建一个名为 TwoDPoints 的新单文档 MFC 应用程序项目。该应用程序具有 MFC 标准样式和本机 Windows 视觉样式，以及默认项目设置。创建项目后，可以通过单击 Project > Add New Item 创建一个包含类 C2DPoints 的文件。该文件应为 Visual C++ 头文件，使用建议的文件名 TwoDPointsClass.h。将文件添加到项目后，可以将表 8.1 中的代码键入其中，或通过复制粘贴操作添加。无论哪种情况，只要代码在文件中，你就可以查看类视图窗口，类 C2DPoints 应该与更熟悉的视图类、文档类等一起出现。图 8.1 显示了此时的类视图窗口，其中类 C2DPoints 已展开，以便显示其成员函数和变量。

表 8.1 二维点类的清单

```
01 /* Listing of the file TwoDPointsClass.h */
02 class C2DPoints
03 {
04     double m_x, m_y;
05     public:
06     C2DPoints( ) { }
07     void Adjust2DPoint(double x, double y) { m_x = x; m_y = y; }
08     void Show2DPoint(CDC* pDC) { pDC->SetPixel(int(m_x),int(m_y),0); }
09 };
```

图 8.1 类视图中看到的类 C2DPoints

有了这个新类，添加代码来创建文件夹 Chap81_TwoDPoints 中包含的示例项目 TwoDPoints 就相对容易了。将 C2DPoints 类的对象添加到项目中的一个重要步骤是，确保类头文件 TwoDPointsClass.h 出现在文档头文件 TwoDPointsDoc.h 的“include”语句中。如果你在类视图中右键单击文档类，并从选项菜单中选择 Add > Add Variable 来向文档类添加成员变量，则会自动完成此操作。然后，当将类 C2DPoints 作为新成员变量的“变量类型”输入时，添加成员变量向导会将 TwoDPointsClass.h 文件的 include 语句插入到文件 TwoDPointsDoc.h 中。它还将声明对象的代码插入到同一文件中类 CTwoDPointsDoc 的声明中。但是请注意，手动添加（即不使用添加成员变量向导）所有 C2DPoints 对象作为 CTwoDPointsDoc 的成员变量，也需要手动插入 include 语句。由于 C2DPoints 类中包含空构造函数，C2DPoints 对象可以直接作为文档类的成员变量使用简单的声明来声明。

MFC 添加成员变量向导通常会在文档类构造函数的顶部插入成员变量的默认初始化——在此例中，是插入到文件 TwoDPointsDoc.cpp 的函数 CTwoDPointsDoc 中。在本章的示例中，我们将覆盖文档类中的任何默认初始化，并直接在 OnNewDocument 函数中执行适当的初始化。然后，当程序通过 File > New 命令生成新文档时，这些初始化将应用。

此时，让我们打开文件夹 Chap8\1_TwoDPoints 并将准备好的示例 TwoPoints 带入开发环境。使用类视图，你可以看到 C2DPoints 类的文档类成员变量 Point1。C2DPoints 类的数组 PointArray[500] 是另一个文档类成员变量（请记住，数组大小是手动插入到声明中的）。整数变量 NumRandPoints 也已声明。总体而言，程序 TwoPoints 并不复杂。类文件 TwoDPointsClass.h 已添加到项目中。但是，除此之外，代码仅插入到文档类的 OnNewDocument 函数和视图类的 OnDraw 函数中。视图类没有成员变量。表 8.2 显示了 OnNewDocument 函数。在表 8.2 中，第 07 行在坐标 (100,100) 处初始化 Point1。然后，第 08–14 行随机生成 500 个点，x 值范围为 200 到 300，y 值范围为 50 到 150。第 11 行和第 12 行使用 rand() 函数，每行“+”号后面的符号产生 0 到 100 之间均匀分布的随机数。

当此程序运行时，OnNewDocument 函数执行以设置所有点坐标，然后 OnDraw 函数显示它们。OnDraw 函数如表 8.3 所示。

表 8.2 来自 TwoDPointsDoc.cpp 的 OnNewDocument 清单

```
01 /* This is the listing of OnNewDocument */
02 BOOL CTwoDPointsDoc::OnNewDocument()
03 {
04   if (!CDocument::OnNewDocument()) return FALSE;
05   // TODO: add reinitialization code here
06   // (SDI documents will reuse this document)
07   Point1.Adjust2DPoint(100,100);
08   NumRandPts = 500;
09   for (int i = 0; i < NumRandPts; i++)
10   {
11     int RandX = 200 + rand()%100;
12     int RandY = 50 + rand()%100;
13     PointArray[i].Adjust2DPoint(RandX,RandY);
14   }
15   return TRUE;
16 }
```

表 8.3 来自 TwoDPointsView.cpp 的 OnDraw 清单

```
01 /* This is the listing of OnDraw */
02 void CTwoDPointsView::OnDraw(CDC* pDC)
03 {
04   CTwoDPointsDoc* pDoc = GetDocument();
05   ASSERT_VALID(pDoc); if(!pDoc)return;
06   // TODO: add draw code for native data here
07   pDoc->Point1.Show2DPoint(pDC);
08   for (int i = 0; i < pDoc->NumRandPts; i++)
09   {
10   pDoc->PointArray[i].Show2DPoint(pDC);
11   }
12 }
```

