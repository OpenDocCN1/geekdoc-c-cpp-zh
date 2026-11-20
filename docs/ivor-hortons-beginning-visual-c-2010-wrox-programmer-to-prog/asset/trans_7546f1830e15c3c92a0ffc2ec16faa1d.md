

## 类的静态函数成员

通过将函数成员声明为 static，你使其独立于类的任何特定对象。在静态函数内部引用类的成员时，必须使用限定名称（就像普通全局函数访问公共数据成员一样）。静态成员函数的优势在于，即使类不存在任何对象，它也存在且可以被调用。在这种情况下，只能使用静态数据成员，因为它们是唯一存在的成员。因此，即使不确定类是否存在任何对象，你也可以调用类的静态函数成员来检查静态数据成员。因此，你可以使用静态成员函数来确定类的一些对象是否已被创建，或者确实创建了多少个对象。

当然，在对象定义之后，静态成员函数可以访问类对象的私有成员以及公共成员。静态函数可能具有以下原型：

```
static void Afunction(int n);
```

静态函数可以通过如下语句针对特定对象进行调用：

```
aBox.Afunction(10);
```

其中 aBox 是类的一个对象。同一个函数也可以不引用对象而被调用。在这种情况下，语句将采用以下形式：

```
CBox::Afunction(10);
```

其中 CBox 是类名。使用类名和作用域解析运算符是为了告诉编译器函数 Afunction() 属于哪个类。

## 类对象的指针和引用

使用指针，尤其是类对象的引用，在面向对象编程中非常重要，特别是在指定函数参数时。类对象可能包含大量数据，因此通过将函数参数指定为对象来使用按值传递机制会非常耗时且低效，因为每个实参对象都会被复制。还有一些涉及引用的技术对于某些类操作是必不可少的。正如你将看到的，如果不使用引用参数，你就无法编写拷贝构造函数。

## 对象的指针

你声明类对象指针的方式与声明其他指针相同。例如，类型为 CBox 的对象指针通过以下语句声明：

```
CBox* pBox(nullptr); // Declare a pointer to CBox
```

现在你可以像通常一样，使用地址运算符将 CBox 对象的地址存储在此赋值中：

```
pBox = &cigar;       // Store address of CBox object cigar in pBox
```

正如你在 Compare() 成员函数的定义中使用 this 指针时所见，你可以使用对象指针来调用函数。你可以像这样为指针 pBox 调用函数 Volume()：

```
cout << pBox->Volume();      // Display volume of object pointed to by pBox
```

同样，这里使用了间接成员访问运算符。这是大多数程序员用于此类操作的典型表示法，因此从现在起，我将统一使用它。

## 试一试：类的指针

让我们再多练习一下间接成员访问运算符。我们将以示例 Ex7_10.cpp 为基础，但稍作更改。

![](img/cd2ccde59e96c04ece6f9813fb59cffa_443_0.png)

// Ex7_13.cpp
// Exercising the indirect member access operator
#include <iostream>
using std::cout;
using std::endl;

class CBox
{
public:
   // Constructor definition
   explicit CBox(double lv = 1.0, double bv = 1.0, double hv = 1.0)
   {
      cout << endl << "Constructor called.";
      m_Length = lv;       // Set values of
      m_Width = bv;        // data members
      m_Height = hv;
   }

   // Function to calculate the volume of a box
   double Volume() const
   {
      return m_Length*m_Width*m_Height;
   }

   // Function to compare two boxes which returns true
   // if the first is greater than the second, and false otherwise
   bool Compare(CBox* pBox) const
   {
      if(!pBox)
      return 0;
      return this->Volume() > pBox->Volume();
   }

private:
    double m_Length;    // Length of a box in inches
    double m_Width;     // Width of a box in inches
    double m_Height;    // Height of a box in inches
};

int main()
{
    CBox boxes[5];      // Array of CBox objects declared
    CBox match(2.2, 1.1, 0.5);  // Declare match box
    CBox cigar(8.0, 5.0, 1.0);  // Declare cigar Box
    CBox* pBox1(cigar); // Initialize pointer to cigar object address
    CBox* pBox2(nullptr); // Pointer to CBox initialized to null

    cout << endl
         << "Address of cigar is " << pBox1   // Display address
         << endl
         << "Volume of cigar is "   // Volume of object pointed to
         << pBox1->Volume();

    pBox2 = match;      // Compare via pointers
    if(pBox2->Compare(pBox1))
        cout << endl
             << "match is greater than cigar";
    else
        cout << endl
             << "match is less than or equal to cigar";

    pBox1 = boxes;      // Set to address of array
    boxes[2] = match;   // Set 3rd element to match
    cout << endl         // Now access thru pointer
         << "Volume of boxes[2] is " << (pBox1 + 2)->Volume();

    cout << endl;
    return 0;
}
```

如果你运行该示例，输出将类似于这里显示的内容：

```
Constructor called.
Constructor called.
Constructor called.
Constructor called.
Constructor called.
Constructor called.
Constructor called.
Constructor called.
Address of cigar is 0012FE20
Volume of cigar is 40
match is less than or equal to cigar
Volume of boxes[2] is 1.21
```

当然，对象 cigar 的地址值在你的 PC 上可能会有所不同。

## 工作原理

对类定义的唯一更改并非实质性的。你已修改 Compare() 函数，使其接受指向 CBox 对象的指针作为参数。你在函数中添加了一个 if 语句，以防范参数可能为 null 的情况。既然你了解了 const 成员函数，你就将 Compare() 声明为 const，因为它不会修改对象。函数 main() 只是以各种相当任意的方式练习指向 CBox 类型对象的指针。

在 main() 函数中，在声明数组 boxes 以及 CBox 对象 cigar 和 match 之后，你声明了两个指向 CBox 对象的指针。第一个 pBox1 用对象 cigar 的地址初始化，第二个 pBox2 初始化为 nullptr。所有这些都与你将指针应用于基本类型时的方式完全相同。你使用的是指向自己定义的类型的指针这一事实并没有区别。

你使用 pBox1 配合间接成员访问运算符来生成所指向对象的体积，并显示结果。然后你将 match 的地址赋给 pBox2，并在调用比较函数时使用这两个指针。因为函数 Compare() 的参数是指向 CBox 对象的指针，所以该函数在为对象调用 Volume() 函数时使用间接成员访问运算符。

为了演示在使用 pBox1 选择成员函数时可以对其进行地址运算，你将 pBox1 设置为类型为 CBox 的数组 boxes 的第一个元素的地址。在这种情况下，你选择数组的第三个元素并计算其体积。这与 match 的体积相同。

从输出中可以看出，CBox 对象的构造函数被调用了七次：五次是因为数组 boxes，另外一次分别对应对象 cigar 和 match。

总的来说，使用类对象指针与使用基本类型（如 double）的指针几乎没有区别。

## 类对象的引用

引用在与类一起使用时才真正发挥作用。与指针一样，声明和使用类对象引用的方式与我们声明和使用基本类型变量引用的方式几乎没有区别。例如，要声明对象 cigar 的引用，你会这样写：

```
CBox& rcigar(cigar); // Define reference to object cigar
```

要使用引用来计算对象 cigar 的体积，你只需在原本应出现对象名的地方使用引用名即可：

```
cout << rcigar.Volume(); // Output volume of cigar thru a reference
```

如你所记得，引用充当其所引用对象的别名，因此用法与使用原始对象名完全相同。

