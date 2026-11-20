

weak_ptr<T> 存储一个指向 shared_ptr 的指针。weak_ptr<T> 不会递增或递减链接的 shared_ptr 的引用计数，因此当引用它的最后一个 shared_ptr 被销毁时，它不会阻止对象被销毁及其内存被释放。

指向给定对象 obj 的 shared_ptr<T> 的引用计数，在每次创建新 shared_ptr 时递增，在每次销毁一个 shared_ptr<T> 对象时递减。当指向 obj 的最后一个 shared_ptr<T> 对象被销毁时，obj 也会被销毁。

使用 shared_ptr 对象可能会不小心创建引用循环。从概念上讲，引用循环是指一个 shared_ptr 对象 pA 指向另一个 shared_ptr 对象 pB，而 pB 指向 pA。在这种情况下，两者都无法被销毁。在实际中，这种情况发生的方式要复杂得多。weak_ptr 对象旨在避免引用循环问题。通过使用 weak_ptr 对象指向某个只有一个 shared_ptr 对象指向的对象，你可以避免引用循环。当该单个 shared_ptr 对象被销毁时，它指向的对象也会被销毁。与该 shared_ptr 关联的任何 weak_ptr 对象随后将不再指向任何对象。

## 使用 unique_ptr 对象

unique_ptr 对象以唯一的方式存储指针。没有其他 unique_ptr 对象可以包含相同的地址，因此被指向的对象实际上由 unique_ptr 对象拥有。当 unique_ptr 对象被销毁时，它指向的对象也会被销毁。

你可以像这样创建和初始化智能指针：

```
unique_ptr<CBox> pBox { new CBox {2,2,2} };
```

pBox 的行为将与任何普通指针完全相同，你可以以同样的方式使用它来调用 CBox 对象的公共成员函数。最大的区别是，你不再需要担心从堆中删除 CBox 对象。

下面是你在第 5 章中见过的一段代码的版本，已修改为使用 unique_ptr：

```
#include <iostream>
#include <memory>

std::unique_ptr<double> treble(double); // Function prototype

int main()
{
    double num {5.0};
    std::unique_ptr<double> ptr {};
    ptr = treble(num);
    std::cout << "Three times num = " << 3.0*num << std::endl;
    std::cout << "Result = " << *ptr << std::endl;
}

std::unique_ptr<double> treble(double data)
{
    std::unique_ptr<double> result {new double {}};
    *result = 3.0*data;
    return result;
}
```

这将产生你预期的结果。在调用 treble() 的语句执行后，ptr 指向一个值为 15.0 的 double。你不能复制 unique_ptr 对象，也不能按值将其传递给函数。treble() 函数创建一个局部 unique_ptr<double> 对象，修改其指向的值，并返回它。当无法复制时，treble() 函数如何返回 unique_ptr<double> 对象？当你从函数返回 unique_ptr 对象时，std::move() 用于将指针从局部 unique_ptr 对象移动到由调用函数接收的对象。将指针从一个 unique_ptr 移动到另一个 unique_ptr 会转移被指向对象的所有权，因此源 unique_ptr 对象将包含 nullptr。当你在容器中存储 unique_ptr 对象时，这会有影响。本章后面我将向你展示如何在 STL 容器中存储智能指针。

make_unique<T>() 函数模板在堆上创建一个新的 T 对象，然后创建一个指向该对象的 unique_ptr<T> 对象。你传递给 make_unique<T>() 的参数是 T 类构造函数的参数。下面是如何创建一个持有 CBox 对象地址的 unique_ptr 对象：

```
auto pBox = std::make_unique<CBox>(2.0, 3.0, 4.0);
```

这在堆上创建一个 CBox 对象，并将其地址存储在新的 unique_ptr<CBox> 对象 pBox 中。除了不能复制这一事实外，你可以像使用普通指针一样使用 pBox。

make_unique<>() 的另一个版本可以创建一个指向自由存储区中新数组的 unique_ptr 对象。例如：

```
auto pBoxes = std::make_unique<CBox[]>(6);
```

这条语句在堆上创建一个包含六个 CBox 对象的数组，并将数组的地址存储在 unique_ptr<CBox[]> 对象中。你将数组类型作为函数模板参数，将数组维度作为函数参数。你通过对 unique_ptr 对象 pBoxes 进行索引来访问数组元素。例如：

```
pBoxes[1] = CBox(1.0, 2.0, 3.0);
```

这将数组中的第二个元素设置为一个具有你所见尺寸的 CBox 对象。因此，unique_ptr 对象的行为就像普通数组的数组名一样。

## 使用 shared_ptr 对象

你可以使用 shared_ptr<T> 构造函数显式定义 shared_ptr 对象，但最好使用 make_shared<T>() 函数，该函数在堆上创建类型 T 的对象，然后返回指向它的 shared_ptr<T> 对象，因为内存分配更高效。下面是一个示例：

```
auto pBox = make_shared<CBox>(1.0, 2.0, 3.0); // Points to a CBox object
```

这在堆上创建一个长度、宽度和高度值分别为 1.0、2.0 和 3.0 的 CBox 对象，并将指向它的 shared_ptr<CBox> 对象存储在 pBox 中。

与 unique_ptr 不同，你可以有多个 shared_ptr 对象指向同一个对象。被指向的对象将存活到指向它的最后一个 shared_ptr 对象被销毁为止，然后它也会被销毁。当你从函数返回 shared_ptr 对象时，它会被复制。

你可以用另一个 shared_ptr 初始化 shared_ptr：

```
std::shared_ptr<CBox> pBox2 {pBox};
```

pBox2 指向与 pBox 相同的对象。

使用智能指针的方式与使用普通指针相同：

```
std::cout << "Box volume = " << pBox->volume() << std::endl;
```

使用基类类型定义的智能指针可以存储指向派生类类型的指针。例如，给定你在第 9 章中见过的 CBox 和 CCandyBox 类，你可以这样定义 shared_ptr：

```
shared_ptr<CBox> pBox { new CCandyBox {2,2,2} };
```

pBox 指向一个 CCandyBox 对象，因此在这方面智能指针的工作方式也与普通指针相同。

如果你在函数中使用局部智能指针指向堆上的对象，当函数返回时，该对象的内存将自动释放——假设你不是从函数返回智能指针。你可以将智能指针用作类成员。如果你正在定义一个使用智能指针来跟踪堆对象的类，你不需要实现析构函数来确保在类对象销毁时释放对象的内存。默认构造函数会为每个是智能指针的成员调用析构函数。

## 访问智能指针中的原始指针

你有时需要访问智能指针包含的地址，这称为原始指针。本书后面你将看到，在 MFC 中有些情况下需要原始指针，因为 MFC 成员函数不接受智能指针作为参数。为智能指针对象调用 get() 成员将返回原始指针，你可以将其传递给需要它的函数。

为智能指针调用 reset() 成员会将原始指针重置为 nullptr。当没有其他包含相同地址的智能指针时，这将导致被指向的对象被销毁。

## 转换智能指针

你不能将 static_cast、dynamic_cast 和 const_cast 等标准转换运算符与智能指针一起使用。当你需要转换智能指针时，必须使用 static_pointer_cast、dynamic_pointer_cast 和 const_pointer_cast 来代替标准运算符。当你使用 dynamic_pointer_cast 将 shared_ptr<T> 对象转换为 shared_ptr<Base> 对象时，如果 Base 不是 T 的基类，结果将是一个包含 nullptr 的 shared_ptr。智能指针的转换操作定义为 memory 头文件中的函数模板。

## 算法

算法是 STL 函数模板，它们对由迭代器提供的一组对象进行操作。因为对象是通过迭代器访问的，所以算法不需要知道对象的来源。对象可以由迭代器从容器甚至流中检索。因为迭代器的工作方式类似指针，所有接受迭代器作为参数的 STL 函数都同样适用于普通指针。

如你将看到的，你将经常协同使用容器、迭代器和算法，如图 10-1 所示。

