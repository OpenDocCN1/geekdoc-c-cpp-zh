

## 摘要

完成这一小时后，你现在应该已经熟悉如何在 C++ 中创建指针和引用，并理解它们的优缺点。

指针是保存内存地址的变量，而引用是别名。
两者都提供了间接引用的形式，使函数能够更加……嗯，更具功能性。
然而，在许多情况下，你会发现引用是更好的选择。

## 问答

问：既然引用更容易，为什么还要有指针？
答：引用不能为 NULL，也不能重新赋值。指针提供了更大的灵活性，但使用起来稍微困难一些。

问：你什么时候会从函数中按值返回？
答：如果被返回的对象是局部的，你必须按值返回，否则你将返回一个指向不存在对象的引用。

问：鉴于按引用返回存在危险，为什么不总是按值返回？
答：按引用返回效率高得多。节省了内存，程序运行也更快。

问：我可以去哪所大学学习成为小丑？
答：可以去俄亥俄州小丑艺术学院（Ohio College of Clowning Arts），这是一所“致力于教授学生古老而可敬的小丑艺术”的高等学府。该校位于俄亥俄州路易斯维尔，提供30周的课程。课程包括小丑塑造、肢体小丑表演，以及小丑的气球和魔术。
学费从1,295美元到1,495美元不等。访问 www.ohiocollegeclowningarts.com 获取更多信息。

## 工作坊

现在你已经有机会学习关于指针和引用的高级主题，可以回答几个问题并完成一些练习，以巩固你的知识。

### 测验

- 1. 处理大量数据时，哪种方法更好？
  - A. 按引用传递
  - B. 按值传递
  - C. 两种方法同样有效

- 2. 什么关键字可以防止被调用的函数更改指针的值？
  - A. static
  - B. enum
  - C. const

- 3. 你可以创建指向指针变量的引用吗？
  - A. 可以
  - B. 不可以
  - C. 关你什么事

## 答案

- 1. A. 按引用传递，因为按值传递会对传递的变量制作副本。对于大型对象，这可能需要相当多的时间和内存。

- 2. C. 使用 const 关键字告诉编译器防止被调用的函数更改指针的值。你获得了按值传递的保护，而无需支付制作副本的代价。

- 3. A. 可以，但你在这样做时可能需要小心，因为这可能会让人困惑——尤其是考虑到指针本身就很令人困惑。

## 活动

- 1. 修改 Leak 程序，在调用 TheFunction() 时使用指针，并使用正确的删除方法来防止内存泄漏。

- 2. 修改 ObjectRef 和 RefPasser 程序，在函数调用前后显示变量的地址。这将有助于了解涉及的机制。

要查看这些活动的解决方案，请访问本书网站 http://cplusplus.cadenhead.org。

此页故意留空

## 第14小时

## 调用高级函数

### 本小时你将学到：

- 如何重载成员函数
- 如何支持带有动态分配变量的类
- 如何初始化对象
- 如何创建拷贝构造函数

### 重载的成员函数

在第5小时“调用函数”中，你学习了如何通过编写多个同名但参数不同的函数来实现函数重载。成员函数也可以重载。

这由清单14.1中的 Rectangle 程序演示，该程序实现了一个 Rectangle 类，包含两个 drawShape() 函数。一个不带参数，根据对象的当前值绘制矩形。另一个带有两个值，宽度和长度，并使用这些值绘制矩形，忽略当前值。

### 清单14.1 Rectangle.cpp 的完整文本

```cpp
#include <iostream>

class Rectangle
{
public:
    Rectangle(int width, int height);
    ~Rectangle(){}

    void drawShape() const;
    void drawShape(int width, int height) const;

private:
    int width;
    int height;
};

Rectangle::Rectangle(int newWidth, int newHeight)
{
    width = newWidth;
    height = newHeight;
}

void Rectangle::drawShape() const
{
    drawShape(width, height);
}

void Rectangle::drawShape(int width, int height) const
{
    for (int i = 0; i < height; i++)
    {
        for (int j = 0; j < width; j++)
        {
            std::cout << "*";
        }
        std::cout << "\n";
    }
}

int main()
{
    Rectangle box(30, 5);
    std::cout << "drawShape() \n";
    box.drawShape();
    std::cout << "\ndrawShape(40, 2): \n";
    box.drawShape(40, 2);
    return 0;
}
```

Rectangle 程序显示两个由星号组成的矩形：

```
drawShape():
********************************
********************************
********************************
********************************
********************************
drawShape(40, 2):
****************************************
****************************************
```

在第9-10行，drawShape() 函数被重载。这些重载类函数的实现在第23-38行。

不带参数的 drawShape() 版本通过调用带有两个参数的版本并传递当前成员变量来工作。这避免了在两个重载函数中重复相似代码。当代码被重复以执行相同任务时，你对其中一个函数所做的后续更改可能会在另一个中被忽略，从而给你的程序引入错误。

第40-48行的 main 函数创建一个 Rectangle 对象并两次调用 drawShape()，第一次不带参数，第二次传递两个整数。

编译器根据输入的参数数量和类型决定调用哪个函数。一个名为 drawShape() 的潜在第三个重载函数可以接受一个尺寸，并将其同时用作宽度和高度。

### 使用默认值

就像普通函数可以有一个或多个默认值一样，类的每个函数也可以。声明默认值的相同规则适用，如清单14.2中的 Rectangle2 程序所示。

### 清单14.2 Rectangle2.cpp 的完整文本

```cpp
#include <iostream>

class Rectangle
{
public:
    Rectangle(int width, int height);
    ~Rectangle(){}
    void drawShape(int aWidth, int aHeight,
        bool useCurrentValue = false) const;
private:
    int width;
    int height;
};

Rectangle::Rectangle(int aWidth, int aHeight)
{
    width = aWidth;
    height = aHeight;
}
void Rectangle::drawShape(
    int aWidth,
    int aHeight,
    bool useCurrentValue
) const
{
    int printWidth;
    int printHeight;
    if (useCurrentValue == true)
    {
        printWidth = width;
        printHeight = height;
    }
    else
    {
        printWidth = aWidth;
        printHeight = aHeight;
    }

    for (int i = 0; i < printHeight; i++)
    {
        for (int j = 0; j < printWidth; j++)
        {
            std::cout << "*";
        }
        std::cout << "\n";
    }
}

int main()
{
    Rectangle box(20, 5);
    std::cout << "drawShape(0, 0, true)...\n";
    box.drawShape(0, 0, true);
    std::cout << "\n\ndrawShape(25, 4)...\n";
    box.drawShape(25, 4);
    return 0;
}
```

该程序产生以下输出：

```
drawShape(0, 0, true)...
************************
************************
************************
************************
drawShape(25, 4)...
************************
************************
************************
************************
************************
```

清单14.2 用一个带有默认参数的单个函数替换了重载的 drawShape() 函数。该函数在第8-9行声明，接受三个参数。前两个，aWidth 和 aHeight，是整数。第三个，useCurrentValue，是一个布尔值（true 或 false），默认为 false。

该函数的实现从第20行开始。第三个参数 useCurrentValue 被求值。如果为 true，则使用成员变量 width 和 height 来设置局部变量 printWidth 和 printHeight。

如果 useCurrentValue 为 false，无论是因为它默认为 false 还是被用户设置为该值，则使用前两个参数来设置 printWidth 和 printHeight。

