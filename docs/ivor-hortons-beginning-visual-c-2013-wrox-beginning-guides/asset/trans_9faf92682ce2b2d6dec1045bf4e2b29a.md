

你无法预先知道用户将创建什么样的元素类型序列，因此 Sketcher 必须能够处理任何元素序列。这表明，使用基类指针存储最近创建的元素的地址可能会简化事情。你将能够在不确切知道元素类型的情况下调用元素类函数。例如，你不需要知道元素是什么就可以绘制它。只要你通过基类指针访问元素，就可以通过调用虚函数来让元素自行绘制。要实现这一点，你所要做的就是确保定义元素的类共享一个公共基类，并且你希望在运行时以多态方式调用的所有函数都在基类中声明为虚函数。你可以如图 14-12 所示组织元素类。

![](img/a15a882028969bf2beb78a417e3d0eec_727_0.png)

图中的每个箭头都指向一个基类。如果需要添加另一种类型的元素，请从 CElement 派生另一个类。

你可以通过在类视图中右键单击 Sketcher 并从弹出菜单中选择“添加类”来创建 CElement 类。从已安装模板列表中选择 MFC，然后在中间窗格中选择 MFC 类。当你在对话框中单击“添加”按钮时，将显示另一个对话框，你可以在其中指定类名并选择基类，如图 14-13 所示。

![](img/a15a882028969bf2beb78a417e3d0eec_728_0.png)

图 14-13

我已将类名填写为 CElement，并从下拉列表中选择 CObject 作为基类。当你单击“完成”按钮时，将生成类定义的代码：

```
#pragma once

// CElement command target

class CElement : public CObject
{
public:
    CElement();
    virtual ~CElement();
};
```

为你声明的唯一成员是一个构造函数和一个虚析构函数，它们的桩定义出现在 Element.cpp 文件中。你可以看到，类向导已包含 #pragma once 指令，以确保头文件的内容不会被包含到另一个文件中多次。

你可以使用基本相同的过程添加其他元素类。由于其他元素类的基类是 CElement 而不是 MFC 类，你应将类别设置为 C++，模板设置为 C++ 类。选择“虚析构函数”选项。对于 CLine 类，类向导对话框应如图 14-14 所示。

![](img/a15a882028969bf2beb78a417e3d0eec_729_0.png)

图 14-14

类向导默认将头文件和 .cpp 文件的名称提供为 Line.h 和 Line.cpp，但你可以将它们更改为不同的名称，或将代码添加到现有文件中。你将为基类定义获得一个 Element.h 的 #include 指令。创建 CLine 类后，对 CRectangle、CCircle 和 CCurve 执行相同操作。完成后，你应该拥有包含 CElement 所有四个子类定义的 .h 文件，每个类都带有一个构造函数和一个虚析构函数。

## 在视图中存储临时元素

在我讨论如何绘制草图元素时，很明显，当按住左键拖动鼠标时，将创建并绘制一系列临时元素对象。所有元素的基类都是 CElement，因此你可以将类型为 std::shared_ptr<CElement> 的智能指针添加到视图类中，以存储临时元素的地址。你可以考虑将 unique_ptr 作为候选者，但最终你需要在鼠标事件处理函数中访问元素指针，而同一个指针存储在文档对象的容器中。unique_ptr 不允许这样做。

首先，你可以在 #pragma once 指令之后为 memory 头文件和 Element.h 添加 #include 指令。接下来，右键单击 CSketchView 并选择“添加 ➤ 添加变量”选项。m_pTempElement 变量的类型将是 std::shared_ptr<CElement>，并且应像之前添加的两个数据成员一样设置为 protected。你将能够在 WM_MOUSEMOVE 消息处理程序中使用 m_pTempElement 指针来测试是否存在先前的临时元素，因为在没有临时元素时它将是 nullptr。

## CElement 类

你将随着 Sketcher 功能的增加而逐步开发元素类定义——但你现在需要什么呢？某些数据项（例如颜色和位置）对所有类型的元素都是通用的，因此你可以将它们放在 CElement 基类中，以便在派生类中继承。定义特定元素属性的其他数据成员将在所属的派生类中声明。

CElement 类将包含在派生类中实现的虚函数，以及对所有派生类通用的数据和函数成员。虚函数是指通过 CElement* 指针针对特定对象以多态方式选择的函数。你可以使用“添加成员向导”将这些成员添加到 CElement 类，但为了进行更改，请手动修改类。目前，你可以将 CElement 类定义修改为如下内容：

```
class CElement: public CObject
{
protected:
    CPoint m_StartPoint;        // Element position
    int m_PenWidth;             // Pen width
    COLORREF m_Color;           // Color of an element
    CRect m_EnclosingRect;      // Rectangle enclosing an element

public:
    virtual ~CElement();
    virtual void Draw(CDC* pDC) {}        // Virtual draw operation

    // Get the element enclosing rectangle
    const CRect& GetEnclosingRect() const { return m_EnclosingRect; }

protected:
    // Constructors protected so they cannot be called outside the class
    CElement();
    CElement(const CPoint& start, COLORREF color, int penWidth = 1);
};
```

我已将构造函数设置为 protected，以防止它们从类外部被调用。新构造函数将仅从派生类中调用。它有三个参数，笔宽带有默认值，因为大多数情况下笔宽将为 1。目前，将在派生类中继承的数据成员存储元素的位置、颜色和笔宽，以及标识元素所占区域的外接矩形。

类中有两个成员函数定义：

- GetEnclosingRect() 返回 m_EnclosingRect。当需要使元素所占区域失效时，将使用此函数。
- 一个虚函数 Draw()，将在派生类中实现以绘制元素。Draw() 函数需要传递一个指向 CDC 对象的指针，以提供对在设备上下文中绘制所需函数的访问。

你可能会想将 Draw() 成员声明为 CElement 类中的纯虚函数，并将其定义留给派生类——毕竟，它在这里没有任何有意义的内容。通常，你会这样做，但 CElement 从 CObject 继承了一个称为序列化的功能，你将稍后使用它将元素对象存储在文件中。序列化要求 CElement 不是抽象类，以便可以创建此类型的对象。如果你想使用 MFC 的序列化功能，你的类不能是抽象类，并且必须具有无参构造函数。

> 注意 序列化是将对象写入文件的通用术语。

你可以将新构造函数的定义添加到 Element.cpp：

```
CElement::CElement(const CPoint& start, COLORREF color, int penWidth) :
    m_StartPoint { start }, m_PenWidth { penWidth }, m_Color { color } {}
```

所有成员都在构造函数初始化列表中初始化，因此构造函数体不需要代码。

## CLine 类

你可以将 CLine 类的定义修改为如下内容：

```
class CLine : public CElement
{
public:
 virtual ~CLine(void);
 virtual void Draw(CDC* pDC) override; // Function to display a line

 // Constructor for a line object
 CLine(const CPoint& start, const CPoint& end, COLORREF aColor);

protected:
 CPoint m_EndPoint; // End point of line

protected:
 CLine(); // Default constructor should not be used
};
```

线由两个点定义，即从 CElement 继承的 m_StartPoint 和 m_EndPoint。该类具有一个公共构造函数，其中包含定义线所需值的参数，而无参默认构造函数已移至类的 protected 部分，以防止在外部使用。构造函数参数是 const 引用，以避免复制参数。在 Draw() 成员声明中使用 override 关键字可确保编译器验证它是否正确重写了基类函数。

## 实现 CLine 类

你将 CLine 成员函数的实现放在由类向导创建的 Line.cpp 文件中。包含到此文件中的 stdafx.h 文件使标准系统

