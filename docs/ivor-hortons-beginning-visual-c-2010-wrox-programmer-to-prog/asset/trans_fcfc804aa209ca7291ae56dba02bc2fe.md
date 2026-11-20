

array<Element^>^ elementArray;

public:
    Sketch() : elementArray(nullptr)
    {
        elements = gcnew list<Element^>();
    }

    [OnSerializing]
    void ListToArray(StreamingContext context)
    {
        elementArray = elements->to_array();
    }

    [OnDeserialized]
    void ArrayToList(StreamingContext context)
    {
        elements = gcnew list<Element^>(elementArray);
        elementArray = nullptr;
    }

// Rest of the class definition as before...
}

你有一个新的私有数据成员 elementArray，它在草图被序列化到文件时保存草图中的所有元素。你在构造函数中将其初始化为 nullptr。当序列化 Sketch 对象时，会先调用 ListToArray() 函数，因此该函数会在对象序列化发生之前，将列表容器的内容转移到 elementArray 数组中。然后，包含 elementArray 对象的 Sketch 对象会被写入文件。当反序列化 Sketch 对象时，会重新创建包含 elementArray 成员的对象，之后会调用 ArrayToList() 函数从数组中恢复 elements 容器的内容。该数组不再需要，因此你在函数中将其设置为 nullptr。

目前进展良好，但你还未完全完成。要使草图可序列化，草图中的所有元素也必须可序列化，而且 Curve 类有一个 STL/CLR 容器作为成员，这也是个小问题。Pen 和 Brush 对象不可序列化，因此在草图能够被序列化之前，必须对它们做些处理。

不过，首先你可以将 Serializable 特性添加到 Element 类及其所有子类中。你还可以用 NonSerialized 特性标记 Element 类的 pen 成员。

## 处理 Pen 和 Brush 对象

你无法序列化/反序列化 Pen 或 Brush 对象，但如果你序列化笔或画笔的属性，就能重建它。你可以向 Element 基类添加一些成员来存储所需的属性：

```
[Serializable]
public ref class Element abstract
{
    protected:
        Point position;
        Color color;
        System::Drawing::Rectangle boundRect;
        Color highlightColor;
        float penWidth;
        DashStyle dashStyle;
        [NonSerialized]
        Pen^ pen;
    // Rest of the class as before...
};
```

我已将序列化的所有新增内容以粗体显示。该类有两个额外的 protected 成员，用于存储元素的笔宽和 DashStyle 属性值。

TextElement 类不使用 Pen 对象，因此你应仅在定义几何图形的类中重建 Element 类的 pen 成员。你可以向 Line、Rectangle 和 Circle 类添加以下公共函数：

```
[OnSerializing]
void SavePenAttributes(StreamingContext context)
{
    penWidth = pen->Width;
    dashStyle = pen->DashStyle;
}
```

```
[OnDeserialized]
void CreatePen(StreamingContext context)
{
    pen = gcnew Pen(color, penWidth);
    pen->DashStyle = dashStyle;
}
```

SavePenAttributes() 函数会在对象序列化之前立即被调用，以填充 penWidth 和 dashStyle 成员，使其准备好进行序列化。CreatePen() 函数会在对象反序列化之后被调用，它将从序列化过程保存的属性中重新创建笔对象。

在 TextElement 类中，你应使用 NonSerialized 特性标记 brush 成员。然后，你必须在反序列化 TextElement 对象后提供重建该对象的方法。

```
[Serializable]
public ref class TextElement : Element
{
    protected:
    String^ text;
    Font^ font;
    [NonSerialized]
    SolidBrush^ brush;
    public:
    [OnDeserialized]
    void CreateBrush(StreamingContext context)
    {
        brush = gcnew SolidBrush(color);
    }

// Rest of the class as before...
};
```

CreateBrush() 函数会在对象反序列化后被调用，用于重建 brush 成员。重建 SolidBrush 对象不需要任何额外信息，因为它只需 color 成员可用，而该成员本身也是可序列化的。

## 使 Curve 类可序列化

Curve 类需要处理继承的 pen 成员，还必须处理不可序列化的 vector 容器。你可以对 Curve 类中的容器使用与 Sketch 类容器相同的技巧，因此请将类定义修改为如下内容：

```
[Serializable]
public ref class Curve : Element
{
private:
    [NonSerialized]
    vector<Point>^ points;
    array<Point>^ pointsArray;

public:
    Curve(Color color, Point p1, Point p2, float penWidth) : pointsArray(nullptr)
    {
        // Code for the constructor as before...
    }

    [OnSerializing]
    void SavePenAndVectorData(StreamingContext context)
    {
        penWidth = pen->Width;
        dashStyle = pen->DashStyle;
        pointsArray = points->to_array();
    }

    [OnDeserialized]
    void RestorePenAndVectorData(StreamingContext context)
    {
        pen = gcnew Pen(color, penWidth);
        pen->DashStyle = dashStyle;
        points = gcnew vector<Point>(pointsArray);
        pointsArray = nullptr;
    }

    // Rest of the class definition as before...
};
```

这段代码的工作原理应该不难理解。points 成员现在不再被序列化，但你有一个新的类成员 pointsArray，它将以可序列化的形式存储点。

在对象序列化之前立即调用的 SavePenAndVectorData() 函数会设置 penWidth、dashStyle 和 pointsArray 成员，使其准备好进行序列化。RestorePenAndVectorData() 函数会在曲线对象反序列化后恢复笔和 vector 容器。不要忘记向 Sketch.h 和 Elements.h 添加 System::Runtime::Serialization 命名空间的 using 声明。

## 为草图实现文件操作

CLR Sketcher 中已就位文件操作的菜单项和工具栏按钮。如果你在“属性”窗口中双击“文件 → 保存”、“文件 → 另存为...”和“文件 → 打开”菜单项的 Click 事件属性，就会为它们全部就位事件处理程序。然后，只需为每个工具栏按钮的 Click 事件从下拉列表中选择相应的事件处理程序即可。你现在要做的就是提供代码，使它们按你想要的方式工作。

## 为文件操作创建对话框

工具箱中有用于打开和保存文件的标准对话框，你可以同时使用这两个。从工具箱将 OpenFileDialog 和 saveFileDialog 拖动到 Form1 的设计窗口中。你可以将 (name) 属性值更改为 saveFileDialog 和 openFileDialog。将两个对话框的 Title 属性值更改为你想要在标题栏中显示的任何内容。你还可以将 saveFileDialog 中的 FileName 属性更改为 sketch；这是首次使用对话框时将显示的默认文件名。定义一个存放草图的文件夹是个好主意，所以现在就创建一个；你可以使用类似 C:\CLR Sketches 的路径。你可以将默认目录指定为两个对话框 InitialDirectory 属性的值。两个对话框都有一个 Filter 属性，用于指定对话框显示的文件列表的筛选条件。DefaultExt 属性指定文件的默认扩展名，因此将其设置为 ske。你可以将两个对话框的 Filter 属性值设置为

```
"CLR Sketches|*.ske| All files|*.*."
```

FilterIndex 属性的默认值为 1，这决定了默认应用第一个文件筛选条件。如果你想应用第二个文件筛选条件，请将 FilterIndex 的值设置为 2。验证 saveFileDialog 的 ValidateNames 和 overwritePrompt 属性的默认值是否为 true；这样，当即将覆盖现有草图时，会提示用户。

## 记录草图的保存状态

在实现“文件 → 保存”菜单项的事件处理程序之前，让我们先考虑一下逻辑将如何工作。当你单击“文件 → 保存”菜单项时，会发生什么取决于当前草图是否之前保存过。如果草图从未保存过，你希望显示文件保存对话框；如果草图之前已保存，你只需将草图写入文件而不显示对话框。要使此功能正常工作，你需要一种方法来记录草图是否已保存。一种方法是向 Sketch 类添加一个名为 saved 的 public bool 类型成员。你可以在 Sketch 类构造函数中将其初始化为 true，因为你不想保存空草图。对草图的任何更改都应导致 saved 设置为 false，并且每次保存草图时都应将其设置为 true。Form1_MouseUp() 处理程序向草图添加新元素，因此需要对此进行更新：

```
private: System::Void Form1_MouseUp(System::Object^ sender, System::Windows::Forms::MouseEventArgs^ e)
```

