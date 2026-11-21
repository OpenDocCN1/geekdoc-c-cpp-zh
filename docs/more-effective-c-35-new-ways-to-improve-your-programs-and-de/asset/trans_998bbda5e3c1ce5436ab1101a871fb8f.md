
## 为现有类添加引用计数

迄今为止我们讨论的一切都假设我们能够访问感兴趣类的源代码。但如果我们想将引用计数的好处应用到某个类 Widget 上，而这个类位于我们无法修改的库中，该怎么办呢？无法让 Widget 继承自 RCObject，因此我们无法将智能 RCPtr 与其配合使用。我们就没办法了吗？

并非如此。通过对我们的设计进行一些小修改，我们可以为任何类型添加引用计数。

首先，让我们考虑一下，如果可以让 Widget 继承自 RCObject，我们的设计会是什么样子。在这种情况下，我们需要为客户端添加一个 RCWidget 类，但之后一切都将与我们的 String/StringValue 示例类似，RCWidget 扮演 String 的角色，Widget 扮演 StringValue 的角色。设计如下所示：

![](img/cf6caacae3d358edd9446ba5c4af14fa_224_0.png)

我们现在可以应用计算机科学中的一条格言：大多数问题都可以通过增加一层间接性来解决。我们添加一个新类 CountHolder 来保存引用计数，并让 CountHolder 继承自 RCObject。我们还让 CountHolder 包含一个指向 Widget 的指针。然后，我们用同样智能的 RCIPtr 模板替换智能 RCPtr 模板，RCIPtr 模板了解 CountHolder 类的存在。（RCIPtr 中的 "I" 代表 "indirect"，即间接。）修改后的设计如下所示：

![](img/cf6caacae3d358edd9446ba5c4af14fa_224_1.png)

正如 StringValue 是对 String 客户端隐藏的实现细节一样，CountHolder 也是对 RCWidget 客户端隐藏的实现细节。事实上，它是 RCIPtr 的实现细节，因此嵌套在该类中。RCIPtr 的实现如下：

```cpp
template<class T>
class RCIPtr {
public:
    RCIPtr(T* realPtr = 0);
    RCIPtr(const RCIPtr& rhs);
    ~RCIPtr();
    RCIPtr& operator=(const RCIPtr& rhs);
    T* operator->() const;
    T& operator*() const;
    RCObject& getRCObject()    // give clients access to
    { return *counter; }    // isShared, etc.
private:
    struct CountHolder: public RCObject {
        ~CountHolder() { delete pointee; }
        T* pointee;
    };
    CountHolder *counter;
    void init();
};
```

```cpp
template<class T>
void RCIPtr<T>::init()
{
    if (counter->isShareable() == false) {
        T *oldValue = counter->pointee;
        counter = new CountHolder;
        counter->pointee = oldValue ? new T(*oldValue) : 0;
    }
    counter->addReference();
}
```

```cpp
template<class T>
RCIPtr<T>::RCIPtr(T* realPtr)
    : counter(new CountHolder)
{
    counter->pointee = realPtr;
    init();
}
```

```cpp
template<class T>
RCIPtr<T>::RCIPtr(const RCIPtr& rhs)
    : counter(rhs.counter)
{
    init();
}
```

```cpp
template<class T>
RCIPtr<T>::~RCIPtr()
{
    counter->removeReference();
}
```

```cpp
template<class T>
RCIPtr<T>& RCIPtr<T>::operator=(const RCIPtr& rhs)
{
    if (counter == rhs.counter) {
        counter->removeReference();
        counter = rhs.counter;
        init();
    }
    return *this;
}
```

```cpp
template<class T>
T* RCIPtr<T>::operator->() const
{
    return counter->pointee;
}
template<class T>
T& RCIPtr<T>::operator*() const
{
    return *(counter->pointee);
}
```

如果将此实现与 RCPtr 的实现进行比较，你会发现它们在概念上是相同的。它们的区别仅在于：RCPtr 对象直接指向值，而 RCIPtr 对象通过中间的 CountHolder 对象指向值。

有了 RCIPtr，实现 RCWidget 就很容易了，因为 RCWidget 中的每个函数都是通过底层 RCIPtr 将调用转发给 Widget 对象来实现的。例如，如果 Widget 如下所示，

```cpp
class Widget {
public:
    Widget(int size);
    Widget(const Widget& rhs);
    ~Widget();
    Widget& operator=(const Widget& rhs);
    void doThis() const;
    int showThat() const;
};
```

RCWidget 将定义如下：

```cpp
class RCWidget {
public:
    RCWidget(int size): value(new Widget(size)) {}
    void doThis()
    {
        if (value.getRCObject().isShared()) { // do COW if
            value = new Widget(*value); // Widget is shared
        }
        value->doThis();
    }
    int showThat() const { return value->showThat(); }
private:
    RCIPtr<Widget> value;
};
```

## 引用计数

请注意，RCWidget 构造函数如何通过 new 运算符（参见第 8 条）将其接收到的参数传递给 Widget 构造函数；RCWidget::doThis 如何调用 Widget 类中的 doThis；以及 RCWidget::showThat 如何返回其 Widget 对应项所返回的内容。还要注意，RCWidget 没有声明拷贝构造函数、赋值运算符和析构函数。与 String 类一样，无需编写这些函数。得益于 RCIPtr 类的行为，默认版本会做正确的事。

如果你觉得创建 RCWidget 如此机械，可以将其自动化，那么你是对的。编写一个以类似 Widget 的类作为输入并生成类似 RCWidget 的类作为输出的程序并不困难。如果你编写了这样的程序，请告诉我。

## 评估

让我们摆脱小部件、字符串、值、智能指针和引用计数基类等细节。这为我们提供了一个后退一步、从更广阔的背景下审视引用计数的机会。在那个更一般的背景下，我们必须解决一个更高层次的问题，即：引用计数何时是一种合适的技术？

引用计数实现并非没有代价。每个引用计数值都会随身携带一个引用计数，大多数操作都需要以某种方式检查或操纵这个引用计数。因此，对象值需要更多内存，并且在处理它们时有时会执行更多代码。此外，引用计数类的底层源代码比实现较简单的类要复杂得多。未引用计数的字符串类通常独立存在，而我们最终的 String 类除非辅以三个辅助类（StringValue、RCObject 和 RCPtr），否则毫无用处。诚然，我们更复杂的设计在值可以共享时承诺更高的效率，它消除了跟踪对象所有权的需求，并促进了引用计数思想和实现的可重用性。尽管如此，这四个类必须被编写、测试、记录和维护，这比编写、测试、记录和维护一个单一类要多得多的工作。即使是经理也能看出来。

引用计数是一种优化技术，其前提是对象通常会共享值（另见第 18 条）。如果这个假设不成立，引用计数将比更传统的实现使用更多内存，并且会执行更多代码。另一方面，如果你的对象确实倾向于具有共同值，引用计数应该能为你节省时间和空间。你的对象值越大，能够同时共享值的对象越多，你节省的内存就越多。你能够在对象之间复制和赋值的次数越多，你节省的时间就越多。创建和销毁一个值的代价越高，你在那里节省的时间也就越多。简而言之，引用计数在以下条件下最有助于提高效率：

- 相对较少的值被相对较多的对象共享。这种共享通常通过对赋值运算符和拷贝构造函数的调用产生。对象/值比率越高，引用计数的论据就越充分。

- 对象值的创建或销毁代价高昂，或者它们占用大量内存。即使是这种情况，除非这些值可以被多个对象共享，否则引用计数也不会给你带来任何好处。

判断这些条件是否满足只有一个可靠的方法，而那种方法不是猜测或依赖程序员的直觉（另见第 16 条）。判断你的程序是否能从引用计数中受益的可靠方法是对其进行性能分析或插桩。这样你就可以发现创建和销毁值是否是性能瓶颈，并可以测量对象/值比率。只有在掌握了这些数据后，你才能确定引用计数的好处（有很多）是否超过了其缺点（也有很多）。

即使满足上述条件，采用引用计数的设计仍可能不合适。某些数据结构（例如，有向图）会导致自引用或循环依赖结构。这类数据结构倾向于产生孤立的对象集合，无人使用，其引用计数永远不会降至零。这是因为未使用结构中的每个对象都至少被同一结构中的另一个对象指向。工业级垃圾回收器使用特殊技术来查找此类结构并将其消除，但我们在此处考察的简单引用计数方法不容易扩展以包含此类技术。

即使效率不是你的首要考虑，引用计数也可能很有吸引力。如果你发现自己因不确定谁有权删除什么而感到负担沉重，引用计数可能正是你需要的减轻负担的技术。许多程序员仅出于这个原因就专注于引用计数。

让我们以一个技术细节结束这次讨论，来处理一个剩余的悬而未决的问题。当 RCObject::removeReference 递减对象的引用计数时，它会检查新计数是否为 0。如果它
