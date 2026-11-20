

你可能会认为可以在 .cpp 文件中定义每个内联函数，并在函数定义中添加关键字 inline，但这里的问题是内联函数最终并不是“真正的”函数。因为每个函数体中的代码必须直接插入到调用位置，所以在编译包含函数调用的文件时，函数定义必须可用。如果不可用，你会得到链接器错误，程序将无法运行。如果你希望成员函数是内联的，必须将函数定义包含在类的 .h 文件中。它们可以在类定义内定义，也可以在 .h 文件中紧随其后定义。你应该将需要的任何全局内联函数放入 .h 文件，并将该文件 #include 到任何使用它们的 .cpp 文件中。

要将 GetHeight() 函数添加为内联函数，在 Class View 选项卡上右键单击 CBox，并从上下文菜单中选择 Add/Add Function...。然后可以在显示的对话框中输入定义函数的数据，如图 8-11 所示。

![](img/cd2ccde59e96c04ece6f9813fb59cffa_539_0.png)

### 图 8-11

可以通过从下拉列表中选择将返回类型指定为 double，也可以直接输入。对于列表中未出现的类型，可以直接从键盘输入。选择 inline 复选框可确保 GetHeight() 将作为内联函数创建。请注意将函数声明为 static、virtual 或 pure 的其他选项。如你所知，静态成员函数独立于类的任何对象存在。你将在第 9 章中学习虚函数和纯虚函数。GetHeight() 函数没有参数，因此无需添加其他内容。单击 OK 按钮将把函数定义添加到 Box.h 中的类定义。如果对 GetWidth()、GetLength() 和 Volume() 成员函数重复此过程，Box.h 中的 CBox 类定义将如下所示：

```
#pragma once
class CBox
{
public:
    explicit CBox(double lv = 1.0, double wv = 1.0, double hv = 1.0);
    ~CBox(void);
private:
    // Length of a box in inches
    double m_Length;
    // Width of a box in inches
    double m_Width;
    // Height of a box in inches
    double m_Height;
public:
    double GetHeight(void)
    {
        return 0;
    }
    double GetWidth(void)
    {
        return 0;
    }
    double GetLength(void)
    {
        return 0;
    }
    // Calculate the volume of a box
    double Volume(void)
    {
        return 0;
    }
};
```

类定义中已添加一个包含内联函数定义的其他 public 部分。你需要修改每个定义以提供正确的返回值，并将函数声明为 const。例如，GetHeight() 函数的代码应更改为：

```
double GetHeight(void) const
{
    return m_Height;
}
```

可以以类似方式更改 GetWidth() 和 GetLength() 函数的定义。Volume() 函数定义应更改为：

```
double Volume(void) const
{
    return m_Length*m_Width*m_Height;
}
```

你也可以直接在显示代码的编辑器窗格中输入其他非内联成员函数，但当然，也可以使用 Add Member Function Wizard 来完成，这将是一次有用的练习。如前所述，在 Class View 选项卡中右键单击 CBox，并从上下文菜单中选择 Add/Add Function... 菜单项。然后可以在出现的对话框中输入要添加的第一个函数的详细信息，如图 8-12 所示。

![](img/cd2ccde59e96c04ece6f9813fb59cffa_541_0.png)

### 图 8-12

在此，我已将 operator+() 函数定义为 public，返回类型为 CBox。参数类型和名称也已在相应字段中输入。必须单击 Add 按钮将参数注册为参数列表中的参数，然后再单击 Finish 按钮。这还会更新 Add Member Function Wizard 对话框底部显示的函数签名。如果有多个参数，则可以输入另一个参数的详细信息，并再次单击 Add 将其添加。我还在对话框中输入了一条注释，Wizard 将在 Box.h 和 Box.cpp 中插入此注释。单击 Finish 时，函数声明将添加到 Box.h 文件中的类定义，函数的骨架定义将添加到 Box.cpp 文件。该函数需要声明为 const，因此必须将此关键字添加到类定义中的 operator+() 函数声明，以及 Box.cpp 中的函数定义。还必须在函数体中添加代码，如下所示：

```
CBox CBox::operator+(const CBox& aBox) const
{
  // New object has larger length and width of the two,
  // and sum of the two heights
  return CBox(m_Length > aBox.m_Length ? m_Length : aBox.m_Length,
              m_Width > aBox.m_Width ? m_Width : aBox.m_Width,
              m_Height + aBox.m_Height);
}
```

需要对之前看到的 operator*() 和 operator/() 函数重复此过程。完成此操作后，Box.h 中的类定义将类似于以下内容：

```
#pragma once

class CBox
{
public:
    explicit CBox(double lv = 1.0, double wv = 1.0, double hv = 1.0);
    ~CBox(void);

    double GetHeight(void) const { return m_Height; }
    double GetWidth(void) const { return m_Width; }
    double GetLength(void) const { return m_Length; }
    double Volume(void) const { return m_Length*m_Width*m_Height; }

    // Overloaded addition operator
    CBox operator+(const CBox& aBox) const;

    // Multiply a box by an integer
    CBox operator*(int n) const;

    // Divide one box into another
    CBox operator/(const CBox& aBox) const;

private:
    // Length of a box in inches
    double m_Length;

    // Width of a box in inches
    double m_Width;

    // Height of a box in inches
    double m_Height;
};
```

你可以随意编辑或重新排列代码——当然，前提是代码仍然正确。我已修改代码并删除了重复的 public 关键字，以便代码在此页面上占用的空间更小一些。

Box.cpp 文件的内容最终将类似于以下内容：

```
#include ".\Box.h"

CBox::CBox(double lv, double wv, double hv)
{
    lv = lv < 0.0 ? 1.0 : lv; // Ensure positive
    wv = wv < 0.0 ? 1.0 : wv; // dimensions for
    hv = hv <= 0.0 ? 1.0 : hv; // the object

    m_Length = lv>wv ? lv : wv; // Ensure that
    m_Width = wv<lv ? wv : lv; // length >= width
    m_Height = hv;
}
```

```
CBox::~CBox(void)
{
}
```

```
// Overloaded addition operator
CBox CBox::operator+(const CBox& aBox) const
{
    // New object has larger length and width of the two,
    // and sum of the two heights
    return CBox(m_Length > aBox.m_Length ? m_Length : aBox.m_Length,
                m_Width > aBox.m_Width ? m_Width : aBox.m_Width,
                m_Height + aBox.m_Height);
}
```

```
// Multiply a box by an integer
CBox CBox::operator*(int n) const
{
    if(n%2)
        return CBox(m_Length, m_Width, n*m_Height); // n odd
    else
        return CBox(m_Length, 2.0*m_Width, (n/2)*m_Height); // n even
}
```

```
// Divide one box into another
CBox CBox::operator/(const CBox& aBox) const
{
    // Temporary for number in horizontal plane this way
    int tc1 = 0;
    // Temporary for number in a plane that way
    int tc2 = 0;

    tc1 = static_cast<int>((m_Length/aBox.m_Length))*
                           static_cast<int>((m_Width/aBox.m_Width)); // to fit this way
    tc2 = static_cast<int>((m_Length/aBox.m_Width))*
                           static_cast<int>((m_Width/aBox.m_Length)); // and that way

    //Return best fit
    return static_cast<int>((m_Height/aBox.m_Height))*(tc1>tc2 ? tc1 : tc2);
}
```

加粗的行是你应该手动修改或添加的行。

非常短的函数（尤其是那些仅返回数据成员值的函数）的定义位于类定义内，因此它们是内联函数。如果单击选项卡查看 ClassView，然后单击 CBox 类名旁边的 ▲，你将看到类的所有成员都显示在下方窗格中。

