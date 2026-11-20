

你可以轻松处理这三种情况。你只需要在这些操作涉及的每个函数中添加对 `SetModifiedFlag()` 的调用。`AddElement()` 的定义出现在 `CSketchDoc` 类定义中。你可以将其扩展为：

```cpp
void AddElement(CElement* pElement) // Add an element to the list
{
   m_ElementList.push_back(pElement);
   SetModifiedFlag(); // Set the modified flag
}
```

你可以通过在 Class View 窗格中单击函数名来访问 `CSketchDoc` 中 `DeleteElement()` 的定义。你应该向其中添加一行，如下所示：

```cpp
void CSketchDoc::DeleteElement(CElement* pElement)
{
   if(pElement)
   {
      m_ElementList.remove(pElement); // Remove the pointer from the list
      delete pElement; // Delete the element from the heap
      SetModifiedFlag(); // Set the modified flag
   }
}
```

请注意，只有当 `pElement` 不是 `nullptr` 时才设置标志，因此你不能随意放置函数调用。

在视图对象中，元素移动发生在由 `WM_MOUSEMOVE` 消息处理程序调用的 `MoveElement()` 成员中，但只有在按下左键时才会更改文档。如果发生右键单击，元素会被放回其原始位置，因此你只需将文档的 `SetModifiedFlag()` 函数调用添加到 `OnLButtonDown()` 函数中，如下所示：

```cpp
void CSketchView::OnLButtonDown(UINT nFlags, CPoint point)
{
   CClientDC aDC(this); // Create a device context
   OnPrepareDC(aDC); // Get origin adjusted
   aDC.DPtoLP(&point); // convert point to Logical

   if(m_MoveMode)
   {
      // In moving mode, so drop the element
      m_MoveMode = false; // Kill move mode
      m_pSelected = nullptr; // De-select the element
      GetDocument()->UpdateAllViews(0); // Redraw all the views
      GetDocument()->SetModifiedFlag(); // Set the modified flag
      return;
   }
   // Rest of the function as before...
}
```

你调用视图类继承的 `GetDocument()` 成员来获取文档对象的指针，然后使用该指针调用 `SetModifiedFlag()` 函数。现在你已覆盖所有更改文档的位置。

如果你构建并运行 Sketcher，并修改文档或向其中添加元素，那么在退出程序时现在会收到保存文档的提示。当然，File ➞ Save 菜单选项目前除了清除修改标志并将空文件保存到磁盘外，什么也不做。你必须实现序列化才能将文档正确写入磁盘，而这正是下一步。

## 序列化文档

第一步是实现 CSketchDoc 类的 Serialize() 函数。在该函数中，你必须添加代码来序列化 CSketchDoc 的数据成员。你在类中声明的数据成员如下：

```cpp
protected:
    int m_PenWidth;          // Current pen width
    CSize m_DocSize;         // Document size
    ElementType m_Element;   // Current element type
    COLORREF m_Color;        // Current element color
    std::list<CElement*> m_ElementList; // List of elements in the sketch
```

这些是必须序列化的数据成员，以便能够反序列化 CSketchDoc 对象。所需要做的就是在类的 Serialize() 成员中插入存储和检索这五个数据成员的语句。然而，有一个小问题。list<CElement*> 对象不可序列化，因为该模板不派生自 CObject。事实上，没有任何 STL 容器可序列化，因此你始终需要自己负责序列化 STL 容器。

然而，并非全无希望。如果你能序列化容器中指针所指向的对象，那么在我们想要读取时就能重建容器。

> 注意 MFC 确实定义了可序列化的容器类，例如 CList。但是，如果你在 Sketcher 中使用了这些类，你就不会学习如何使类可序列化。

你可以使用以下代码为文档对象实现序列化：

```cpp
void CSketchDoc::Serialize(CArchive& ar)
{
    if (ar.IsStoring())
    {
        ar << m_Color          // Store the current color
           << static_cast<int>(m_Element) // the current element type as an integer
           << m_PenWidth      // and the current pen width
           << m_DocSize;      // and the current document size

        ar << m_ElementList.size(); // Store the number of elements in the list

        // Now store the elements from the list
        for(auto iter = m_ElementList.begin(); iter != m_ElementList.end(); ++iter)
        {
            ar << *iter;          // Store the element
        }
    }
    else
    {
        int elementType(0);       // Stores element type
        ar >> m_Color             // Retrieve the current color
           >> elementType         // Retrieve the current type as an integer
           >> m_PenWidth          // and the current pen width
           >> m_DocSize;          // and the current document size

        m_Element = static_cast<ElementType>(elementType);

        size_t elementCount(0);   // Count of number of elements
        CElement* pElement(nullptr); // Element pointer
        ar >> elementCount;       // retrieve the element count
        // Now retrieve all the elements and store in the list
        for(size_t i = 0 ; i < elementCount ; ++i)
        {
            ar >> pElement;
            m_ElementList.push_back(pElement);
        }
    }
}
```

对于三个数据成员，你只需使用 `CArchive` 类中重载的提取和插入运算符。这对数据成员 `m_Color` 也适用，尽管其类型是 `COLORREF`，因为类型 `COLORREF` 与类型 `long` 相同。`m_Element` 成员的类型是 `ElementType`，序列化过程不会直接处理它。但是，`enum` 类型是整数类型，因此你可以将其强制转换为整数进行序列化，然后在将值强制转换回 `ElementType` 之前先将其作为整数反序列化。

对于元素列表 `m_ElementList`，你首先将列表中的元素计数存储到存档中，因为你需要这个值才能读取元素。然后你在 `for` 循环中将列表中的元素写入存档。你使用 `<<` 运算符将 `*iter`（即类型为 `CElement*` 的指针）写入存档。序列化机制会识别 `*iter` 是一个指针，并负责将 `*iter` 所指向的元素写入存档。

`if` 的 `else` 子句负责从存档中读取文档对象。你使用提取运算符按写入时的相同顺序从存档中检索前四个成员。元素类型被读入局部整数变量 `elementType`，然后作为正确类型存储在 `m_Element` 中。

你读取存档中记录的元素数量，并将其本地存储在 `elementCount` 中。最后，你使用 `elementCount` 来控制从存档中读取元素并将其存储到列表中的 `for` 循环。请注意，你不需要做任何特殊处理来考虑元素最初是在堆上创建的这一事实。序列化机制会自动负责将元素恢复到堆上。

如果你在反序列化对象时想知道 `list<CElement*>` 对象从何而来，它将由序列化过程使用 `CSketchDoc` 类的默认构造函数创建。基本文档对象及其未初始化的数据成员就是以这种方式创建的。像魔法一样，不是吗？

序列化文档类数据成员所需的就是这些，但序列化列表中的元素会导致调用元素类的 Serialize() 函数来存储和检索元素本身，因此你也需要为这些类实现序列化。

## 序列化元素类

所有形状类都可序列化，因为你将它们从基类 CElement 派生，而 CElement 又派生自 CObject。你将 CObject 指定为 CElement 的基类，唯一的原因就是为了获得序列化支持。请确保每个形状类都实际定义了默认构造函数。反序列化过程要求定义此构造函数。

你现在可以通过在类定义和实现中添加适当的宏，并在每个类的 Serialize() 函数成员中添加代码来序列化其数据成员，从而为每个形状类添加序列化支持。你可以从基类 CElement 开始，你需要按如下方式修改类定义：

```cpp
class CElement: public CObject
{
DECLARE_SERIAL(CElement)
protected:
    int m_PenWidth;        // Pen width
    COLORREF m_Color;      // Color of an element
    CRect m_EnclosingRect; // Rectangle enclosing an element

public:
    virtual ~CElement();   // Virtual draw operation
    virtual void Draw(CDC* pDC, CElement* pElement=0) {} // Move an element
    virtual void Move(const CSize& aSize) {}
    CRect GetBoundingRect() const; // Get the bounding rectangle for an element
    virtual void Serialize(CArchive& ar); // Serialize function for the class

protected:
    CElement(void);        // Here to prevent it being called
};
```

你添加了 DECLARE_SERIAL() 宏和虚函数 Serialize() 的声明。你已经拥有由应用程序向导创建的默认构造函数。你将其更改为类中的 protected，尽管只要它在类定义中显式出现，其访问说明符是什么都无关紧要。它可以是 public、protected 或 private，序列化仍然有效。但是，如果你忘记在类中包含默认构造函数，那么在编译 IMPLEMENT_SERIAL() 宏时会收到错误消息。

你应该为每个派生类 CLine、CRectangle、CCircle、CCurve 和 CText 添加 DECLARE_SERIAL() 宏，并以相关类名作为参数。你还应该为每个类添加 Serialize() 函数的声明，作为公共成员。

