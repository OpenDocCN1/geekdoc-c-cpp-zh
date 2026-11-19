

现在看起来就像第 31 行和第 32 行的变量声明。在第 35 行和第 36 行，这些对象通过使用 DefineRectangle 函数被具体定义。程序的其余部分显示每个矩形的规格、面积以及周长。名为 ShowPerim 的新函数已在第 12 行声明。它在第 25–28 行中有原型声明，并计算和显示矩形周长。它在 main() 的第 39 行和第 43 行中应用。请注意，第 06 行中成员变量的声明利用了数据成员的默认私有状态，并未具体定义其状态。最后，请注意所有成员函数都已声明为公有。由于我们计划从 main() 访问每个函数，只有当它们是公有时才能做到这一点。

当你进入文件夹 Chap32_RectanglesEC 并生成并执行此项目时，你应预期结果将非常类似于图 3.1 所示，只是增加了周长信息。

## 3.3 使用独立文件

在开发较大程序时，通常使用独立文件来对程序代码进行模块化组织。使用 C++ 类实现此目的的一种方法是将类声明和成员函数原型移至单独的文件。为了说明这一点，我们采用当前的矩形示例程序并对其进行重新排列，使其拥有独立文件。这种新安排现在包含在文件夹 Chap33_RectanglesSF 中，其中头文件 RectanglesSF.h 已用于类 CRectangles。此类头文件可以在 Visual C++ 项目中通过单击“文件” > “添加新项”来创建。当“添加新项”窗口出现（类似于图 1.5）时，窗口左侧应高亮显示“Visual C++”，右侧应为“头文件 (.h)”。然后可以输入所需的文件名（在此例中为 RectanglesSF），无需扩展名（因为默认为“.h”），接着单击“添加”按钮。“添加新项”窗口随后关闭，新文件的空间将出现在 Visual Studio 的“编辑”窗口中，以便可以将文本键入文件（或剪切并粘贴）。

表 3.3 RectanglesSF.h 清单

```
01 /* This is the header file RectanglesSF.h */
02 #include <stdio.h>
03 #include "conio.h"
04 class CRectangles
05 {
06 double m_length, m_width;
07 public:
08 CRectangles() {}
09 DefineRectangle(double l, double w) {
10 m_length = l;
11 m_width = w;
12 }
13 ShowSpecs() {
14 printf("\n\n\n This Rectangle has length = %8.2f", m_length);
15 printf("\n and width = %8.2f\n", m_width);
16 }
17 ShowArea() {
18 double area;
19 area = m_length*m_width;
20 printf("\n Rectangle Area = %8.2f \n",area);
21 }
22 ShowPerim() {
23 double perim;
24 perim = 2*m_length+2*m_width;
25 printf("\n Rectangle Perimeter = %8.2f \n",perim);
26 }
27 };
```

我们的 RectanglesSF.h 文件如表 3.3 所示。请注意，它以第 02 行和第 03 行中针对 stdio.h 和 conio.h 的“包含”语句开头。然后在第 04–23 行中完成包含函数原型的完整类声明。类声明的最后一个右括号和结束分号位于第 23 行。

程序文件 RectanglesSF.cpp 如表 3.4 所示，现在仅包含最重要的程序代码，主要使用 Rectangles 类的成员函数。请注意，它以第 02 行中的“包含”语句开头，以将头文件与程序文件关联。然后函数 main() 包含在第 03–17 行中，与上面第 3.2 节中的 main() 非常相似。

我们将使用此 RectanglesSF 项目来探讨 Visual C++ 开发环境的几个功能，用于探索和操作项目代码。通过双击文件 RectanglesSF.sln 将 Chap33_RectanglesSF 中包含的项目加载到 Visual C++ 中。加载后，单击“解决方案资源管理器”选项卡或“视图” > “解决方案资源管理器”，将解决方案资源管理器放置在工作区域中。你应该会看到一个带有标签 "RectanglesSF" 的文件夹符号，前面有一个 ">" 符号。单击 ">" 可让你查看可用文件，包括源文件、头文件和资源文件。你还应该看到文件夹上的 ">" 符号。单击每个 ">" 符号将显示“源”下的 RectanglesSF.cpp 文件标签和“头文件”下的 RectanglesSF.h 标签。此程序在“资源”下不会找到任何文件。“外部依赖项”下的文件已由开发环境自动包含。对于显示的每个文件，双击特定文件标签将把单个文件带入“编辑”窗口，准备好进行查看和编辑。解决方案资源管理器窗口以未锁定形式显示在图 3.2 的左侧。

如果你现在单击“类视图”选项卡或“视图” > “类视图”，你将在工作区域中找到类视图窗口。你应该会看到一个“RectanglesSF”标签，以及“全局函数和变量”的标准标签——单击该标签以查看出现的内容。现在，如果你单击 CRectangles 的标签，你应该会看到所有类成员（包括成员变量和成员函数）出现在类视图窗口的下半部分，如图 3.2 右侧所示。请注意，“锁定符号”出现在私有成员变量上以指示其状态。还要注意，双击任何成员函数或变量都会将“编辑”窗口中的光标移动到显示你单击的数据成员声明或成员函数定义的代码行。如果需要，还会在“编辑”窗口中更改文件以显示相应的程序行。在类视图窗口中单击成员函数和变量，为在更复杂的项目中查看和编辑代码提供了非常方便的工具。

当你生成并执行 RectanglesSF 时，生成的显示窗口应如图 3.3 所示。

![](img/38091df2d0fa8b61e4b8117934be7c84_101_0.png)

图 3.2 RectanglesSF 的解决方案资源管理器和类视图窗口

![](img/38091df2d0fa8b61e4b8117934be7c84_102_0.png)

图 3.3 执行后的 RectanglesSF 显示

### 3.3.1 独立文件的另一种安排

上面讨论的 RectanglesSF 项目展示了使用头文件来帮助组织面向对象程序的方法，即将类定义和成员函数与包含程序 main() 函数的文件分开。包含在 Chap34_RectanglesSF2 中的项目将这一想法更进一步。它不使用两个文件，而是使用三个文件。文件 RectanglesSF2.h 包含类 Rectangles 的声明，但不包含成员函数原型。函数原型在 Functions.cpp 中描述，而只有函数 main() 出现在文件 RectanglesSF2.cpp 中。

图 3.4 显示了 RectanglesSF2 项目中包含的文件。请注意，文件 RectanglesSF2.h、Functions.cpp 和 RectanglesSF2.cpp 现在出现在项目文件夹中。还要注意，.sdf 显然是最大的文件，并且请记住，如果文件空间是问题，可以将其删除。当项目再次由 Visual Studio 打开时，它将被重新创建。当然，要自行探索各个项目文件，请单击 RectanglesSF2.sln 文件将项目带入 Visual Studio 环境。使用解决方案资源管理器窗口查看各个文件。使用类视图窗口浏览类成员——包括成员函数和变量。请注意，在类视图中右键单击成员函数可让你移动到函数声明或函数定义。编译并执行此程序后，你会发现它的运行方式与上面描述的 RectanglesSF 程序非常相似，并且其输出窗口与图 3.3 几乎相同。

| 名称 | 大小 | 类型 |
| :--- | :--- | :--- |
| Functions.cpp | 1 KB | CPP 文件 |
| RectanglesSF2.cpp | 1 KB | CPP 文件 |
| RectanglesSF2.h | 1 KB | H 文件 |
| RectanglesSF2.sdf | 1,920 KB | SQL Server Compact ... |
| RectanglesSF2.sln | 1 KB | Microsoft Visual Studi... |
| RectanglesSF2.v12.suo | 25 KB | Visual Studio 解决方案... |
| RectanglesSF2.vcxproj | 4 KB | VCXPROJ 文件 |
| RectanglesSF2.vcxproj.filters | 2 KB | VC++ 项目筛选器 F... |

图 3.4 项目 RectanglesSF2 中的文件

