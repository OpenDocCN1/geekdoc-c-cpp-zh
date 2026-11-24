
这一行说明 myFract 是 Fraction 类型的对象；也就是说，myFract 用于存储来自你新 Fraction 类的值。myFract 前面的星号（*）说明 myFract 实际上是一个指向 Fraction 的指针。事实上，它指向包含 Fraction 类特定实例数据的结构。

现在你有了一个用于存储 Fraction 的对象，你需要创建一个，就像让工厂为你制造一辆新车一样。这是通过以下行完成的：

```
myFract = [Fraction new];
```

你想要为新的分数分配内存存储空间。表达式

```
[Fraction new]
```

向你新创建的 Fraction 类发送一条消息。你要求 Fraction 类应用 new 方法，但你从未定义过 new 方法，那么它从哪里来呢？该方法是从父类继承的。

你现在准备好为你的 Fraction 设置值了。程序行

```
[myFract setNumerator: 1];
[myFract setDenominator: 3];
```

正好做到了这一点。第一条消息语句向 myFract 发送 setNumerator: 消息。提供的参数是值 1。然后控制权被发送到你为 Fraction 类定义的 setNumerator: 方法。Objective-C 运行时系统知道应该使用这个类中的方法，因为它知道 myFract 是 Fraction 类的一个对象。

在 setNumerator: 方法中，该方法中的单行程序获取作为参数传入的值，并将其存储在实例变量 numerator 中。因此，你已有效地将 myFract 的分子设置为 1。

接下来调用 myFract 上 setDenominator: 方法的消息，其工作方式类似。

在设置好分数后，程序 18.2 随后调用两个 getter 方法 numerator 和 denominator，以从 myFract 中检索相应实例变量的值。然后将结果传递给 printf() 进行显示。

程序接着调用 print 方法。该方法显示消息接收者的分数值。尽管你在程序中看到了如何使用 getter 方法检索分子和分母，但一个单独的 print 方法也被添加到 Fraction 类的定义中，以供说明之用。

程序中的最后一条消息

```
[myFract free];
```

释放了你的 Fraction 对象所使用的内存。

## 定义用于处理分数的 C++ 类

程序 18.3 展示了如何使用 C++ 语言编写实现 Fraction 类的程序。C++ 由 Bjarne Stroustrup 在贝尔实验室发明，并且是基于 C 的第一种面向对象编程语言——至少据我所知是这样！编译此程序时请注意——如果你使用的是可以编译 C 和 C++ 程序的集成开发环境（IDE），并且到目前为止你一直在编写 C 程序，那么你的 IDE 可能会尝试将程序保存为 .c 文件。这样会生成一系列错误消息，可以通过将文件保存为 .cpp 扩展名来避免，以确保你的 IDE 将程序编译为 C++ 程序。

### 程序 18.3 在 C++ 中使用分数

单击此处查看代码图像

```
#include <iostream>

class Fraction
{
private:
    int numerator;
    int denominator;

public:
    void setNumerator (int num);
    void setDenominator (int denom);
    int Numerator (void);
    int Denominator (void);
    void print (Fraction f);
};

void Fraction::setNumerator (int num)
{
    numerator = num;
}

void Fraction::setDenominator (int denom)
{
    denominator = denom;
}

int Fraction::Numerator (void)
{
    return numerator;
}

int Fraction::Denominator (void)
{
    return denominator;
}

void Fraction::print (Fraction f)
{
    std::cout << "The value of the fraction is " << numerator << '/' << denominator << '\n';
}

int main (void)
{
    Fraction myFract;

    myFract.setNumerator (1);
    myFract.setDenominator (3);

    myFract.print (myFract);

    return 0;
}
```

### 程序 18.3 输出

单击此处查看代码图像

分数的值为 1/3

C++ 成员（实例变量）numerator 和 denominator 被标记为 private，以强制实施数据封装；也就是说，防止它们从类外部被直接访问。

setNumerator 方法声明如下：

```
void Fraction::setNumerator (int num)
```

该方法前面带有 Fraction:: 标记，以标识它属于 Fraction 类。

Fraction 的新实例像 C 中的普通变量一样创建，如 main() 中的以下声明所示：

```
Fraction myFract;
```

然后使用以下方法调用将分数的分子和分母分别设置为 1 和 3：

```
myFract.setNumerator (1);
myFract.setDenominator (3);
```

然后使用分数的 print 方法显示分数的值。程序 18.3 中最奇怪的语句可能出现在 print 方法内部，如下所示：

```
std::cout << "The value of the fraction is " << numerator << '/' << denominator << '\n';
```

cout 是标准输出流的名称，类似于 C 中的 stdout。<< 被称为流插入运算符，它提供了一种简便的输出方式。你可能记得，<< 也是 C 的左移运算符。这是 C++ 的一个重要方面：一种称为运算符重载的功能，允许你定义与类关联的运算符。在这里，左移运算符被重载，以便在该上下文中使用时（即，以流作为其左操作数），它会调用一个方法，将格式化的值写入输出流，而不是尝试实际执行左移操作。

作为重载的另一个示例，你可能希望重写加法运算符 +，以便当你尝试将两个分数相加时，如

```
myFract + myFract2
```

会调用你 Fraction 类中的适当方法来处理加法。

跟在 << 后面的每个表达式都会被求值并写入标准输出流。在此示例中，首先写入字符串 "The value of the fraction is "，接着是分数的分子，然后是 /，接着是分数的分母，最后是一个换行符。

C++ 语言功能丰富。有关良好教程的建议，请参阅附录 E，“资源”。

请注意，在前面的 C++ 示例中，getter 方法 Numerator() 和 Denominator() 在 Fraction 类中被定义，但未被使用。

## 定义用于处理分数的 C# 类

作为本章的最后一个示例，程序 18.4 展示了用 C# 编写的分数示例，C# 是由 Microsoft, Inc. 开发的一种编程语言。C# 是 Microsoft Visual Studio 套件的一部分，是 .NET Framework 中的关键开发工具。如果你想尝试 C#，请访问 www.visualstudio.com/en-US/products/visual-studio-express-vs 下载完整产品的免费 Express 版本。

### 程序 18.4 在 C# 中使用分数

单击此处查看代码图像

```
using System;

class Fraction
{
    private int numerator;
    private int denominator;

    public int Numerator
    {
        get
        {
            return numerator;
        }

        set
        {
            numerator = value;
        }
    }

    public int Denominator
    {
        get
        {
            return denominator;
        }

        set
        {
            denominator = value;
        }
    }

    public void print ()
    {
        Console.WriteLine("The value of the fraction is {0}/{1}",
        numerator, denominator);
    }
}

class example
{
    public static void Main()
    {
        Fraction myFract = new Fraction();
        myFract.Numerator = 1;
        myFract.Denominator = 3;
        myFract.print();
    }
}
```

### 程序 18.4 输出

单击此处查看代码图像

分数的值为 1/3

你可以看到 C# 程序与其他两个 OOP 程序略有不同，但你可能仍然能够判断发生了什么。Fraction 类定义首先将两个实例变量 numerator 和 denominator 声明为 private。Numerator 和 Denominator 方法各自将其 getter 和 setter 方法定义为属性。仔细看看 Numerator：

```
public int Numerator
{
    get
    {
        return numerator;
    }
    set
    {
        numerator = value;
    }
}
```

当表达式中需要分子的值时，会执行“get”代码，例如在

```
num = myFract.Numerator;
```

当向方法赋值时，会执行“set”代码，例如在

```
myFract.Numerator = 1;
```
