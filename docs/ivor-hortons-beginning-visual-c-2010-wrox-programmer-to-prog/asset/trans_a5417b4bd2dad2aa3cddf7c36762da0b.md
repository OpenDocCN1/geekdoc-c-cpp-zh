

```
afx_msg void OnColorBlue();
afx_msg void OnElementLine();
afx_msg void OnElementRectangle();
afx_msg void OnElementCircle();
afx_msg void OnElementCurve();
};
```

为您在“事件处理程序向导”对话框中指定的每个处理程序都添加了一条声明。每条声明均以 afx_msg 前缀开头，以指示它是一个消息处理程序。

“事件处理程序向导”还会使用新的消息处理程序自动更新 CSketchDoc 类实现中的消息映射。如果您查看文件 SketcherDoc.cpp，将看到如下所示的消息映射：

```
BEGIN_MESSAGE_MAP(CSketchDoc, CDocument)
ON_COMMAND(ID_COLOR_BLACK, &CSketchDoc::OnColorBlack)
ON_COMMAND(ID_COLOR_RED, &CSketchDoc::OnColorRed)
ON_COMMAND(ID_COLOR_GREEN, &CSketchDoc::OnColorGreen)
ON_COMMAND(ID_COLOR_BLUE, &CSketchDoc::OnColorBlue)
ON_COMMAND(ID_ELEMENT_LINE, &CSketchDoc::OnElementLine)
ON_COMMAND(ID_ELEMENT_RECTANGLE, &CSketchDoc::OnElementRectangle)
ON_COMMAND(ID_ELEMENT_CIRCLE, &CSketchDoc::OnElementCircle)
ON_COMMAND(ID_ELEMENT_CURVE, &CSketchDoc::OnElementCurve)
END_MESSAGE_MAP()
```

“事件处理程序向导”为您标识的每个处理程序都添加了一个 ON_COMMAND() 宏。这会将处理程序名称与消息 ID 关联，因此，例如，成员函数 OnColorBlack() 会被调用来处理 ID 为 ID_COLOR_BLACK 的菜单项的 COMMAND 消息。

“事件处理程序向导”生成的每个处理程序都只是一个骨架。例如，请查看 OnColorBlue() 提供的代码。这也定义在文件 SketcherDoc.cpp 中，因此您可以向下滚动找到它，或者通过切换到“类视图”，在展开类 CSketchDoc 的树后双击函数名来直接转到它（请先确保文件已保存）：

```
void CSketchDoc::OnColorBlue()
{
    // TODO: Add your command handler code here
}
```

如您所见，该处理程序不接受任何参数且不返回任何内容。它目前也什么都不做，但这并不奇怪，因为“事件处理程序向导”无法知道您想对这些消息做什么！

## 编写菜单消息函数

现在，让我们考虑一下应该如何处理新菜单项的 COMMAND 消息。我之前说过，您希望在文档中记录当前元素和颜色，因此需要为 CSketchDoc 类中的每个项添加一个数据成员。

## 添加用于存储颜色和元素模式的成员

您可以通过直接编辑类定义，将所需的数据成员添加到 CSketchDoc 类定义中，但让我们使用“添加成员变量向导”来完成此操作。在“类视图”中右键单击 CSketchDoc 类名，然后从弹出的菜单中选择“添加 ➤ 添加变量”，即可显示向导的对话框。随后您将看到向导的对话框，如图 15-8 所示。

![](img/cd2ccde59e96c04ece6f9813fb59cffa_958_0.png)

图 15-8

我已在对话框中输入了 m_Element 变量的信息，该变量存储要绘制的当前元素类型。我选择了 protected 作为访问权限，因为它不应从类外部直接访问。我还将类型输入为 Element::Type。您将在下一节中定义此类型。单击“完成”按钮后，该变量将添加到 CSketchDoc.h 文件中的类定义。

手动向 CSketchDoc 类添加用于存储元素颜色的成员，以证明这是可行的。其名称为 m_Color，类型为 COLORREF，这是 Windows API 定义的一种类型，用于将颜色表示为 32 位整数。您可以像这样将 m_Color 成员的声明添加到 CSketchDoc 类：

```
class CSketchDoc : public CDocument
{
...
// Generated message map functions
protected:
DECLARE_MESSAGE_MAP()
public:
afx_msg void OnColorBlack();
afx_msg void OnColorRed();
afx_msg void OnColorGreen();
afx_msg void OnColorBlue();
afx_msg void OnElementLine();
afx_msg void OnElementRectangle();
afx_msg void OnElementCircle();
afx_msg void OnElementCurve();

protected:
// Current element type
ElementType m_Element;
COLORREF m_Color; // Current drawing color
}
```

m_Color 成员也是 protected 的，因为没有理由允许公共访问。您随时可以添加函数来访问或更改 protected 或私有类成员的值，其优势在于您可以完全控制可以设置哪些值。当然，您也可以像处理 m_Element 那样使用“添加成员变量向导”对话框；区别在于，您需要在“变量类型:”框中键入 COLORREF，而不是从下拉列表中选择它。

## 初始化新类数据成员

您可以将 ElementType 定义为 enum 类型，如下所示：

```
// Element type definitions
enum ElementType { LINE, RECTANGLE, CIRCLE, CURVE };
```

因为它是 enum 类型，每个可能的值都会自动定义为唯一值。如果将来需要添加更多类型，显然在这里添加它们将非常容易。

对于颜色值，最好使用用 Windows 用于定义相关颜色的值初始化的常量变量。您可以使用以下代码行来实现此目的：

```
// Color values for drawing
const COLORREF BLACK = RGB(0, 0, 0);
const COLORREF RED = RGB(255, 0, 0);
const COLORREF GREEN = RGB(0, 255, 0);
const COLORREF BLUE = RGB(0, 0, 255);
```

每个常量均由 RGB() 初始化，这是您在第 13 章中学习的标准宏。它定义在 wingdi.h 头文件中，该文件作为 windows.h 的一部分包含。提醒一下，该宏的三个参数分别定义颜色值的红色、绿色和蓝色分量。每个参数必须是 0 到 255 之间的整数，0 表示没有颜色分量，255 表示最大颜色分量。RGB(0, 0, 0) 对应黑色，因为没有红色、绿色或蓝色分量。RGB(255, 0, 0) 创建一个具有最大红色分量且无绿色或蓝色贡献的颜色值。您可以通过组合红色、绿色和蓝色分量来创建其他颜色。

您需要一个地方来存放 ElementType 定义和颜色常量，因此请创建一个新头文件并将其命名为 SketcherConstants.h。您可以通过右键单击“解决方案资源管理器”选项卡中的“头文件”文件夹，并从弹出菜单中选择“添加 ➤ 添加新项”菜单选项来创建新文件。在出现的对话框中，将类型选择为“头文件 (.h)”，将头文件名输入为 SketcherConstants，然后单击“添加”按钮。随后您将能够在编辑器窗口中输入常量定义，如下所示：

```
//Definitions of constants

#pragma once

// Element type definitions
enum ElementType { LINE, RECTANGLE, CIRCLE, CURVE };

// Color values for drawing
const COLORREF BLACK = RGB(0,0,0);
const COLORREF RED = RGB(255,0,0);
const COLORREF GREEN = RGB(0,255,0);
const COLORREF BLUE = RGB(0,0,255);
////////////////////////////////////////
```

如您所记得，预处理器指令 #pragma once 的存在是为了确保定义不会在文件中被包含多次。

保存头文件后，您可以在 Sketcher.h 文件开头的 #pragma once 指令之后添加以下 #include 语句：

```
#include "SketcherConstants.h"
```

任何带有针对 Sketcher.h 的 #include 指令的 .cpp 文件都可以使用 enum 类型的常量。

您可以通过在“类视图”中展开“全局函数和变量”来验证新颜色常量现已成为项目的一部分。您将看到已添加的颜色常量的名称现在与其他全局变量一起出现。新元素类型现在作为“类视图”上方窗格中的一种类型出现。

## 修改类构造函数

重要的是要确保在创建文档时，您添加到 CSketchDoc 类的数据成员得到适当初始化。您可以将执行此操作的代码添加到类构造函数中，如下所示：

```
CSketchDoc::CSketchDoc() : m_Element(LINE), m_Color(BLACK)
{
   // TODO: add one-time construction code here
}
```

现在，您已准备好为创建的“元素”和“颜色”菜单项的处理程序函数添加代码。您可以从“类视图”执行此操作。单击第一个处理程序函数的名称 OnColorBlack()。您只需向函数中添加一行代码，因此其代码变为：

```
void CSketchDoc::OnColorBlack()
{
   m_Color = BLACK;    // Set the drawing color to black
}
```

