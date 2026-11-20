

## 创建文档并改进视图

## 本章你将学习：

- 如何使用 STL 列表容器和 STL/CLR 列表容器来存储草图数据
- 如何在 Sketcher 的 MFC 和 CLR 版本中实现绘制草图
- 如何在 MFC Sketcher 的视图中实现滚动
- 如何在光标处创建上下文菜单
- 如何突出显示光标最近的元素，以便为用户移动和删除元素提供反馈
- 如何编程鼠标以移动和删除元素

在本章中，你将扩展 Sketcher 的 MFC 版本，使文档视图更加灵活，在此过程中引入几种新技术。你还将扩展 Sketcher 的 MFC 和 CLR 版本，以将元素存储在封装完整草图的对象中。

## 创建草图文档

Sketcher 应用程序中的文档需要能够存储由任意集合的线条、矩形、圆和曲线以任意顺序组成的草图，而列表是处理此问题的绝佳载体。使用列表还将使你能够更改列表中元素的位置，或在必要时轻松删除元素。因为你定义的所有元素类都包含对象自行绘制的功能，用户将能够通过遍历列表轻松绘制草图。

## 为草图使用 list<T> 容器

你可以定义一个 STL list<CElement*> 容器，用于存储构成草图的形状类实例的指针。你只需在 CSketcherDoc 类定义中将列表声明作为新成员添加即可。你还需要一个成员函数来向列表添加元素，AddElement() 是为此目的取的一个不错（虽然不太原创）的名称：

![](img/cd2ccde59e96c04ece6f9813fb59cffa_1051_0.png)

```
// SketcherDoc.h : interface of the CSketcherDoc class
// #pragma once
#include <list>
#include "CElement.h"
#include "SketcherConstants.h"
class CSketcherDoc: public CDocument
{
protected: // create from serialization only
CSketcherDoc();
DECLARE_DYNCREATE(CSketcherDoc)
// Attributes
public:
// Operations
public:
unsigned int GetElementType() const // Get the element type
{ return m_Element; }
COLORREF GetElementColor() const // Get the element color
{ return m_Color; }
void AddElement(CElement* pElement) // Add an element to the list
{ m_ElementList.push_back(pElement); }
// Rest of the class as before...
protected:
ElementType m_Element; // Current element type
COLORREF m_Color; // Current drawing color
std::list<CElement*>* m_ElementList; // List of elements in the sketch
// Rest of the class as before...
};
```

CSketcherDoc 类现在引用了 CElement 类，因此 SketcherDoc.h 中有一个针对 Elements.h 的 #include 指令。还有一个针对列表头文件的指令，因为你正在使用 STL list<> 模板。

你在堆上创建形状对象，因此可以直接将指针传递给 AddElement() 函数。由于此函数仅添加元素，你已将 AddElement() 的实现放在类定义中。向列表添加元素只需要一条语句，即调用 push_back() 成员函数。创建文档所需的就是这些，但你仍需考虑文档关闭时会发生什么。你必须确保指针列表及其指向的所有元素都能被正确销毁。为此，你需要向 CSketcherDoc 对象的析构函数添加代码。

### 实现文档析构函数

在析构函数中，你首先会遍历列表，删除每个条目所指向的元素。完成后，必须从列表中删除指针。实现此目的的代码如下：

```cpp
CSketcherDoc::~CSketcherDoc(void)
{
   // Delete the element pointed to by each list entry
   for(auto iter = m_ElementList.begin(); iter != m_ElementList.end(); ++iter)
      delete *iter;
   m_ElementList.clear();   // Finally delete all pointers
}
```

你应将此代码添加到 SketcherDoc.cpp 中析构函数的定义。你可以通过类视图直接转到析构函数的代码。

for 循环遍历列表中的所有元素。auto 关键字确保为迭代器 iter 指定正确的类型。当 for 循环结束时，你会调用列表的 clear() 函数以从列表中删除所有指针。

### 绘制文档

由于文档拥有元素列表且该列表受保护，你无法直接从视图使用它。不过，视图的 OnDraw() 成员确实需要能够调用列表中每个元素的 Draw() 成员，因此你需要考虑如何最佳地安排这一点。一种可能性是为文档类的 m_ElementList 成员提供一些 const 迭代器。这将允许视图类对象为每个元素调用 Draw() 函数，但会防止列表被更改。你可以向 CSketcherDoc 类定义添加两个函数来实现此目的：

```cpp
class CSketcherDoc: public CDocument
{
// Rest of the class as before...

// Operations
public:
   unsigned int GetElementType() const   // Get the element type
   { return m_Element; }
   COLORREF GetElementColor() const   // Get the element color
   { return m_Color; }
   void AddElement(CElement* pElement)   // Add an element to the list
   { m_ElementList.push_back(pElement); }
   std::list<CElement*>::const_iterator begin() const   // Get list begin iterator
   { return m_ElementList.begin(); }
   std::list<CElement*>::const_iterator end() const   // Get list end iterator
   { return m_ElementList.end(); }

// Rest of the class as before...
};
```

begin() 函数返回指向列表中第一个元素的迭代器，end() 函数返回指向列表中最后一个元素之后位置的迭代器。迭代器类型在 list<> 类模板中定义为 const_iterator，但由于迭代器类型特定于模板的特定实例，你必须使用列表实例类型来限定类型名。

通过使用你添加到文档类的两个函数，视图的 OnDraw() 函数将能够遍历列表，为每个元素调用 Draw() 函数。OnDraw() 的此实现如下：

```
void CSketcherView::OnDraw(CDC* pDC)
{
  CSketcherDoc* pDoc = GetDocument();
  ASSERT_VALID(pDoc);
  if (!pDoc)
  return;

  CElement* pElement(nullptr);
  for(auto iter = pDoc->begin(); iter != pDoc->end(); ++iter)
  {
    pElement = *iter;
    if(pDC->RectVisible(pElement->GetBoundRect())) // If the element is visible
      pElement->Draw(pDC); // ...draw it
  }
}
Code snippet SketcherView.cpp
```

当 WM_PAINT 消息发送到你的程序时，通常只需要重绘窗口的一部分。当 Windows 向窗口发送 WM_PAINT 消息时，它还会在窗口的客户区中定义一个区域，只有该区域需要重绘。CDC 类提供一个名为 RectVisible() 的成员函数，用于确定你作为参数提供的矩形是否与 Windows 要求重绘的区域重叠。在这里，你使用此函数来确保仅绘制位于 Windows 希望重绘的区域内的元素，从而提高应用程序的性能。

在 for 循环中，你使用文档对象的 begin() 和 end() 成员来遍历列表中的所有元素。auto 关键字会自动确定 iter 的适当类型。在循环内，你解引用 iter 并将其存储在 pElement 变量中。你使用对象的 GetBoundRect() 成员获取每个元素的边界矩形，并在 if 语句中将其传递给 RectVisible() 函数。如果 RectVisible() 返回的值为 true，则为 pElement 当前指向的元素调用 Draw() 函数。结果是，仅绘制与 Windows 标识为无效的区域重叠的元素。屏幕绘制是一项相对耗时的操作，因此仅检查需要重绘的元素，而不是每次都绘制所有内容，可显著提高性能。

## 向文档添加元素

为了使程序中的文档正常工作，你需要做的最后一件事是向 CSketcherView 类的 OnButtonUp() 处理程序添加代码，以将临时元素添加到文档中：

