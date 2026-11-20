

不过，并非全都失去了。如果你能序列化容器中指针所指向的对象，那么在读取时就能重建容器。

> NOTE MFC 定义了诸如 CList 之类的可序列化容器类。但是，如果你在 Sketcher 中使用了这些类，就不会了解如何使一个类可序列化。

你可以使用以下代码为文档对象实现序列化：

```
void CSketchDoc::Serialize(CArchive& ar)
{
    if (ar.IsStoring())
    {
        ar << static_cast<COLORREF>(m_Color)    // Store the current color
           << static_cast<int>(m_Element)       // the element type as an integer
           << m_PenWidth                        // and the current pen width
           << m_DocSize;                        // and the current document size
        ar << m_Sketch.size();                  // Store the number of elements in the list
        // Now store the elements from the list
        for (const auto pElement : m_Sketch)
            ar << pElement.get();               // Store the element pointer
    }
    else
    {
        COLORREF color {};
        int elementType {};
        ar >> color;                            // Retrieve the current color
        ar >> elementType;                      // the element type as an integer
        ar >> m_PenWidth;                       // and the current pen width
        ar >> m_DocSize;                        // and the current document size
        m_Color = static_cast<ElementColor>(color);
        m_Element = static_cast<ElementType>(elementType);
        // Now retrieve all the elements and store in the list
        size_t elementCount {};                 // Count of number of elements
        ar >> elementCount;                     // retrieve the element count
        for (size_t i {} ; i < elementCount ; ++i)
        {
            ar >> pElement;
            m_Sketch.push_back(std::shared_ptr<CElement>(pElement));
        }
    }
}
```

对于四个数据成员，你只需使用 Archive 类中重载的提取和插入运算符即可。这对 m_Color 不适用，因为 ElementColor 类型不可序列化。不过，你可以将其强制转换为 COLORREF 类型，该类型可序列化，因为 COLORREF 类型与 long 类型相同。m_Element 成员的类型是 ElementType，序列化过程也不会直接处理它。不过，你可以将其强制转换为整数进行序列化，然后在将值强制转换回 ElementType 之前，先将其作为整数反序列化即可。

对于元素列表 m_Sketch，你首先存储列表中元素的数量，因为读取元素时需要用到它。然后，你在 for 循环中将列表中 shared_ptr 对象所包含的元素指针写入存档。结果会发生一件了不起的事情。序列化机制会识别出被指向的对象是重建文档所必需的，并会负责将这些对象写入存档。

if 语句的 else 分支用于从存档中读取文档对象。你使用提取运算符按写入时的相同顺序从存档中检索前四个成员。颜色和元素类型被读入局部整数变量 color 和 elementType，然后以正确的类型存储在 m_Color 和 m_Element 成员中。

你读取存档中记录的元素数量，并将其本地存储在 elementCount 中。最后，你使用 elementCount 来控制从存档读取元素并将其存储在列表中的 for 循环。请注意，你不需要做任何特殊处理来考虑元素最初是在堆上创建的这一事实。序列化机制会自动处理将元素恢复到堆上的工作；你只需要将每个元素的指针传递给 shared_ptr<CElement> 构造函数即可。

如果你在反序列化对象时想知道 list<shared_ptr<CElement>> 对象从何而来，它将由序列化过程使用 CSketcherDoc 类的默认构造函数创建。基本文档对象及其未初始化的数据成员就是以这种方式创建的。就像魔法一样，不是吗？

序列化文档类数据成员只需这些，但序列化列表中的元素会导致调用元素类的 Serialize() 函数来存储和检索元素本身，因此你还需要为这些类实现序列化。

## 序列化元素类

原则上，所有元素类都是可序列化的，因为它们的基类 CElement 派生自 CObject。你将 CObject 指定为 CElement 的基类，仅是为了获得序列化支持。请确保为每个元素类定义默认构造函数。反序列化过程要求定义此构造函数。

你可以通过在类定义和实现中添加适当的宏，以及在每个类的 Serialize() 成员函数中添加序列化其数据成员的代码，为每个元素类添加序列化支持。你可以从基类 CElement 开始，需要按如下方式修改类定义：

```
class CElement: public CObject
{
DECLARE_SERIAL(CElement)
protected:
  CPoint m_StartPoint;   // Element position
  int m_PenWidth;        // Pen width
  COLORREF m_Color;        // Color of an element
  CRect m_EnclosingRect;   // Rectangle enclosing an element

public:
    virtual ~CElement();
    virtual void Draw(CDC* pDC, std::shared_ptr<CElement> pElement=nullptr) {}
    virtual void Move(const CSize& aSize) { }        // Move an element
    virtual void Serialize(CArchive& ar) override;   // Serialize object

// Get the element enclosing rectangle
const CRect& GetEnclosingRect() const
{
    return m_EnclosingRect;
}

protected:
// Constructors protected so they cannot be called outside the class
CElement();
CElement(const CPoint& start, COLORREF color, int penWidth = 1);

// Create a pen
void CreateAPen(CDC* pEn, std::shared_ptr<CElement> pElement)
{
    if(!aPen.CreatePen(PS_SOLID, m_PenWidth,
        (this == pElement.get()) ? SELECT_COLOR : m_Color))
    {
        // Pen creation failed
        AfxMessageBox(_T("Pen creation failed."), MB_OK);
        AfxAbort();
    }
}
```

你添加了 DECLARE_SERIAL() 宏和虚函数 Serialize() 的声明。你已经拥有由应用程序向导创建的默认构造函数。你将其在类中更改为 protected，尽管只要它在类定义中显式出现，其访问说明符是什么都无关紧要。它可以是 public、protected 或 private，序列化仍然有效。但是，如果你忘记在类中包含默认构造函数，在编译 IMPLEMENT_SERIAL() 宏时会收到错误消息。

你应该将 DECLARE_SERIAL() 宏添加到每个派生类 CLine、CRectangle、CCircle、CCurve 和 CText 中，以相关类名作为参数。你还应该为每个类的 Serialize() 函数添加一个作为公共成员的覆盖声明。

在文件 Element.cpp 中，你必须在开头添加以下宏：

```
IMPLEMENT_SERIAL(CElement, CObject, VERSION_NUMBER)
```

你可以在 Element.h 文件中通过在其他静态常量之后添加定义来定义静态常量 VERSION_NUMBER：

```
static const UINT VERSION_NUMBER = 1001;   // Version number for serialization
```

然后，当你将宏添加到其他每个元素类的 .cpp 文件时，可以使用同一个常量。例如，对于 CLine 类，你应该添加这一行，

```
IMPLEMENT_SERIAL(CLine, CElement, VERSION_NUMBER)
```

其他元素类也是类似处理。当你修改与文档相关的任何类时，只需更改 Element.h 文件中 VERSION_NUMBER 的定义，新版本号将应用于所有 Serialize() 函数。

### 元素类的 Serialize() 函数

你现在可以为每个元素类实现 Serialize() 成员函数。从 CElement 类开始，将以下定义添加到 Element.cpp：

```
void CElement::Serialize(CArchive& ar)
{
    CObject::Serialize(ar);        // Call the base class function

    if (ar.IsStoring())
    {
        // Writing to the file
        ar << m_StartPoint        // Element position
           << m_PenWidth            // The pen width
           << m_Color                // The element color
           << m_EnclosingRect;      // The enclosing rectangle
    }
    else
    {
        // Reading from the file
        ar >> m_StartPoint        // Element position
           >> m_PenWidth            // The pen width
           >> m_Color                // The element color
           >> m_EnclosingRect;      // The enclosing rectangle
    }
}
```

此函数的形式与 CSketchDoc 类中为你提供的函数相同。CElement 中定义的所有数据成员都由重载的提取和插入运算符支持，因此一切都使用这些运算符来完成。请注意，你必须调用 CObject 类的 Serialize() 成员，以确保继承的数据成员被序列化。

对于 CLine 类，你可以按如下方式编写该函数：

```
void CLine::Serialize(CArchive& ar)
{
    CElement::Serialize(ar);    // Call the base class function

    if (ar.IsStoring())
    {
        // Writing to the file
        ar << m_EndPoint;       // The end point
    }
    else
    {
        // Reading from the file
        ar >> m_EndPoint;       // The end point
    }
}
```

