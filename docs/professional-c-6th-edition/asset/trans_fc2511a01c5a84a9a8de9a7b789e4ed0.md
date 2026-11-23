

此时。重要的是，所有这些意味着从函数返回智能指针是高效的。例如，你可以编写以下create()函数，并如main()所示使用它：

```
unique_ptr<Simple> create()
{
    auto ptr { make_unique<Simple>() };
    // Do something with ptr...
    return ptr;
}
```

```
int main()
{
    unique_ptr<Simple> mySmartPtr1 { create() };
    auto mySmartPtr2 { create() };
}
```

## enable_shared_from_this

从std::enable_shared_from_this派生类，允许对对象调用的成员函数安全地返回指向自身的shared_ptr或weak_ptr。如果没有这个基类，返回指向this的有效shared_ptr或weak_ptr的一种方法是将weak_ptr作为成员添加到类中，并返回它的副本或从它构造的shared_ptr。enable_shared_from_this类为从它派生的类添加了以下两个成员函数：

- shared_from_this(): Returns a shared_ptr that shares ownership of the object
- weak_from_this(): Returns a weak_ptr that tracks ownership of the object

这是一个高级特性，此处不作详细讨论，但以下代码简要演示了其用法。shared_from_this()和weak_from_this()都是公共成员函数。不过，你可能会在公共接口中觉得from_this部分令人困惑，仅作演示，以下类定义了名为getPointer()的自身成员函数：

```
class Foo : public enable_shared_from_this<Foo>
{
    public:
        shared_ptr<Foo> getPointer() {
            return shared_from_this();
        }
};
```

```
int main()
{
    auto ptr1 { make_shared<Foo>() };
    auto ptr2 { ptr1->getPointer() };
}
```

请注意，只有在对象的指针已存储在shared_ptr中时，才能在该对象上使用shared_from_this()；否则，会抛出bad_weak_ptr异常。在示例中，main()中使用make_shared()创建名为ptr1的shared_ptr，其中包含Foo的一个实例。创建此shared_ptr后，可以在该Foo实例上调用shared_from_this()。另一方面，调用weak_from_this()始终是允许的，但如果在对象的指针尚未存储在shared_ptr中的对象上调用它，则可能返回一个空的weak_ptr。

以下是getPointer()成员函数的一个完全错误的实现：

```
class Foo
{
    public:
    shared_ptr<Foo> getPointer() {
        return shared_ptr<Foo>(this);
    }
};
```

如果使用与前面所示相同的main()代码，此Foo实现会导致双重删除。你有两个完全独立的shared_ptr（ptr1和ptr2）指向同一个对象，当它们超出作用域时，都会尝试删除该对象。

## Interoperability of Smart Pointers with C-Style Functions

智能指针与C风格函数的互操作性

通常，C风格函数使用返回类型来指示函数是否正确执行或是否存在任何错误。由于返回类型已用于报告错误，因此使用额外的输出参数从函数返回其他数据。例如：

```
using errcode = int;
errcode my_alloc(int value, int** data) { *data = new int { value }; return 0; }
errcode my_free(int* data) { delete data; return 0; }
```

使用此C风格API，my_alloc()函数返回一个errcode，并在名为data的输出参数中返回分配的数据。在C++23之前，你无法直接将智能指针（如unique_ptr）与my_alloc()一起使用。相反，你可以这样做：

```
unique_ptr<int, decltype(&my_free)> myIntSmartPtr(nullptr, my_free);
int* data { nullptr };
my_alloc(42, &data);
myIntSmartPtr.reset(data);
```

对于相对简单的事情来说，这相当复杂。C++23引入了std::out_ptr()和inout_ptr()函数来帮助解决此问题，两者都定义在<memory>中。使用这些函数，代码片段可以写得更优雅，如下所示：

```
unique_ptr<int, decltype(&my_free)> myIntSmartPtr(nullptr, my_free);
my_alloc(42, inout_ptr(myIntSmartPtr));
```

如果确定传递给inout_ptr()的指针是nullptr，则可以改用out_ptr。

## The Old and Removed auto_ptr

旧的已移除的auto_ptr

旧的、C++11之前的标准库包含一个名为auto_ptr的基本智能指针实现。不幸的是，auto_ptr存在一些严重缺陷。其中一个缺陷是，当在标准库容器（如vector）中使用时，它无法正确工作。C++11正式弃用了auto_ptr，自C++17起，它已从标准库中完全移除。它被unique_ptr和shared_ptr取代。此处提及auto_ptr是为了确保你了解它，并确保你永远不要使用它。

> **警告** 永远不要使用旧的auto_ptr智能指针！相反，默认使用unique_ptr，如果需要共享所有权，则使用shared_ptr。

## SUMMARY

总结

在本章中，你学习了动态内存的方方面面。除了内存检查工具和仔细编码之外，有两个关键要点可以避免与动态内存相关的问题。

首先，你需要了解指针在底层的工作原理。阅读了关于指针的两种不同心智模型后，你现在应该知道编译器如何布局内存：

其次，当涉及所有权时，应避免使用原始指针，并避免使用旧的C风格结构和函数。相反，应使用安全的C++替代方案，例如自动管理内存的对象，如C++ string类、vector容器、智能指针等。

## EXERCISES

练习

通过解决以下练习，你可以练习本章讨论的材料。所有练习的解答都可随书籍网站www.wiley.com/go/proc++-6e上的代码下载获得。但是，如果你在某个练习上卡住了，请先重新阅读本章的部分内容，尝试自己找到答案，再查看网站上的解答。

练习7-1：分析以下代码片段。你能列出发现的任何问题吗？本练习不需要修复问题；那将是练习7-2的任务。

```
const size_t numberOfElements { 10 };
int* values { new int[numberOfElements] };
// Set values to their index value.
for (int index { 0 }; index < numberOfElements; ++index) {
    values[index] = index;
}
// Set last value to 99.
values[10] = 99;
// Print all values.
for (int index { 0 }; index <= numberOfElements; ++index) {
    print("{} ", values[index]);
}
```

练习7-2：重写练习7-1中的代码片段，以使用现代且安全的C++结构。

练习7-3：编写一个基本类来存储带有x、y和z坐标的3-D点。包括接受x、y和z参数的构造函数。编写一个函数，接受一个3-D点并使用std::print()打印其坐标。在main()函数中，动态分配你的类的一个实例，随后调用你的函数。

练习7-4：本章前面，以下函数在越界内存访问的上下文中显示。你能使用安全的C++替代方案来现代化此函数吗？在你的`main()`函数中测试你的解决方案。

```
void fillWithM(char* text)
{
    int i { 0 };
    while (text[i] != '\0') {
        text[i] = 'm';
        ++i;
    }
}
```

## Gaining Proficiency with Classes and Objects

掌握类和对象

## WHAT'S IN THIS CHAPTER?

本章内容

- How to write your own classes with member functions and data members
- How to control access to your member functions and data members
- How to use objects on the stack and on the free store
- What the life cycle of an object is
- How to write code that is executed when an object is created or destroyed
- How to write code to copy or assign objects

- 如何编写带有成员函数和数据成员的自己的类
- 如何控制对成员函数和数据成员的访问
- 如何在栈和自由存储区上使用对象
- 对象的生命周期是什么
- 如何编写在对象创建或销毁时执行的代码
- 如何编写代码以复制或赋值对象

## WILEY.COM DOWNLOADS FOR THIS CHAPTER

本章WILEY.COM下载

请注意，本章的所有代码示例均可在书籍网站www.wiley.com/go/procpp4e的“下载代码”选项卡中，作为本章代码下载的一部分获得。

作为一种面向对象的语言，C++提供了使用对象和编写对象蓝图（称为类）的设施。你当然可以在不使用类和对象的情况下编写C++程序，但这样做，你就无法利用该语言最基本、最有用的方面；不使用类编写C++程序就像去巴黎吃麦当劳一样。要有效地使用类和对象，你必须理解它们的语法和功能。

