

```
auto_ptr<TreeNode> ptn3;
ptn3 = ptn2;       // call to operator=;
                 // what should happen?
```

如果我们只是复制了内部的原始指针，最终会得到两个指向同一对象的 `auto_ptr`。这会导致麻烦，因为每个 `auto_ptr` 在被销毁时都会删除它所指向的对象。这意味着我们会删除一个对象多次。这种双重删除的结果是未定义的（而且通常会造成灾难性后果）。

另一种方案是通过调用 new 来创建所指对象的新副本。这样可以保证不会有多个 `auto_ptr` 指向同一个对象，但可能会为新对象的创建（以及后来的销毁）带来不可接受的性能损失。此外，我们不一定知道应该创建什么类型的对象，因为 `auto_ptr<T>` 对象不一定指向类型 T 的对象；它可能指向从 T 派生的类型 `derived` 的对象。虚拟构造函数（参见第 25 条）可以帮助解决这个问题，但在像 `auto_ptr` 这样的通用类中要求使用它们似乎不合适。

如果 `auto_ptr` 禁止复制和赋值，问题就会消失，但 `auto_ptr` 类采用了更灵活的方案：当复制或赋值 `auto_ptr` 时，对象所有权会被 `转移`：

```
template<class T>
class auto_ptr {
public:
  ...
  auto_ptr(auto_ptr<T>& rhs);   // copy constructor
  auto_ptr<T>&
  operator=(auto_ptr<T>& rhs);  // operator
};
...
```

```
template<class T>
auto_ptr<T>::auto_ptr(auto_ptr<T>& rhs)
{
  pointee = rhs.pointee;      // transfer ownership of
                             // *pointee to *this
  rhs.pointee = 0;            // rhs no longer owns
}                             // anything
```

```
template<class T>
auto_ptr<T>& auto_ptr<T>::operator=(auto_ptr<T>& rhs)
{
    if (this == &rhs)     // do nothing if this
        return *this;     // object is being
                        // to itself
    delete pointee;       // delete currently owned
                        // object
    pointee = rhs.pointee;  // transfer ownership of
    rhs.pointee = 0;      // *pointee from rhs to *this
    return *this;
}
```

请注意，赋值运算符必须在接管新对象之前先删除它拥有的对象。如果不这样做，该对象将永远不会被删除。请记住，除了 auto_ptr 对象本身，没有其他东西拥有 auto_ptr 所指向的对象。

因为在调用 auto_ptr 的拷贝构造函数时会转移对象所有权，所以按值传递 auto_ptr 通常是个非常糟糕的主意。原因如下：

```
// this function will often lead to disaster
void printTreeNode(ostream& s, auto_ptr<TreeNode> p)
{ s << *p; }

int main()
{
    auto_ptr<TreeNode> ptn(new TreeNode);
    ...
    printTreeNode(cout, ptn);   // pass auto_ptr by value
    ...
}
```

当 printTreeNode 的参数 p 被初始化时（通过调用 auto_ptr 的拷贝构造函数），ptn 所指向对象的所有权被转移给 p。当 printTreeNode 执行完毕后，p 离开作用域，其析构函数会删除它所指向的对象（即 ptn 曾经指向的对象）。然而，ptn 不再指向任何东西（其底层指针为空），因此在调用 printTreeNode 后几乎任何尝试使用 ptn 的行为都会导致未定义行为。因此，按值传递 auto_ptr 只有在你确定要将对象所有权转移给（临时的）函数参数时才应这样做。你很少会想要这样做。

这并不意味着你不能将 auto_ptr 作为参数传递，只是按值传递不是正确的做法。应该使用按常量引用传递：

```
// this function behaves much more intuitively
void printTreeNode(ostream& s,
                   const auto_ptr<TreeNode>& p)
{
    s << *p;
}
```

在这个函数中，p 是一个引用，而不是对象，因此不会调用构造函数来初始化 p。当 ptn 传递给这个版本的 printTreeNode 时，它保留对其所指向对象的所有权，并且在调用 printTreeNode 后可以安全地使用 ptn。因此，按常量引用传递 auto_ptr 避免了按值传递带来的风险。

在复制和赋值期间将所有权从一个智能指针转移到另一个智能指针的概念很有趣，但你可能同样对拷贝构造函数和赋值运算符的非传统声明感兴趣。这些函数通常接受 const 参数，但上面的代码并非如此。事实上，上面的代码在复制或赋值过程中会修改这些参数。换句话说，如果 auto_ptr 对象被复制或作为赋值的源，它们就会被修改！

是的，情况正是如此。C++ 足够灵活，允许你这样做，难道不是件好事吗？如果语言要求拷贝构造函数和赋值运算符接受 const 参数，你可能不得不去掉参数的 const 属性或玩其他花招来实现所有权转移！相反，你可以准确地表达你想表达的意思：当对象被复制或作为赋值的源时，该对象会被修改。这可能看起来不直观，但它简单、直接，而且在这种情况下是准确的。

如果你对 auto_ptr 成员函数的这个考察感兴趣，可能希望查看完整的实现。你可以在第 291-294 页找到一个实现，在那里你还会看到标准 C++ 库中的 auto_ptr 模板具有比这里描述的更灵活的拷贝构造函数和赋值运算符。在标准 auto_ptr 模板中，这些函数是成员函数模板，而不仅仅是成员函数。（成员函数模板将在本条的后面部分描述。）

智能指针的析构函数通常如下所示：

```
template<class T>
SmartPtr<T>::~SmartPtr()
{
    if (*this owns *pointee) {
        delete pointee;
    }
}
```

有时不需要进行此测试。例如，auto_ptr 始终拥有它所指向的对象。在其他时候，测试会稍微复杂一些。使用引用计数的智能指针（参见第 29 条）必须在确定是否有权删除其所指向的对象之前调整引用计数。当然，有些智能指针就像原始指针一样：当它们自身被销毁时，对其所指向的对象没有任何影响。

## 实现解引用运算符

现在让我们将注意力转向智能指针的核心，即 operator* 和 operator-> 函数。前者返回所指向的对象。从概念上讲，这很简单：

```
template<class T>
T& SmartPtr<T>::operator*() const
{
    perform "smart pointer" processing;
    return *pointee;
}
```

首先，函数会执行所需的任何处理来初始化或以其他方式使 pointee 有效。例如，如果使用了延迟获取（参见第 17 条），函数可能需要为 pointee 创建一个新对象来指向。一旦 pointee 有效，operator* 函数就会返回指向对象的引用。

请注意，返回类型是引用。返回对象而不是引用会造成灾难性后果，尽管编译器会允许你这样做。请记住，pointee 不一定指向类型 T 的对象；它可能指向从 T 派生的类的对象。如果是这种情况，而你的 operator* 函数返回一个 T 对象，而不是对实际派生类对象的引用，那么你的函数将返回错误类型的对象！（这是切片问题——参见第 13 条。）在你那不幸的 operator* 返回的对象上调用的虚函数，不会调用与所指向对象的动态类型对应的函数。本质上，你的智能指针将无法正确支持虚函数，那样的指针还有多聪明？此外，返回引用效率更高，因为不需要构造临时对象（参见第 19 条）。这是正确性和效率兼得的高兴时刻之一。

如果你是那种喜欢担心的人，你可能会想，如果有人在空智能指针（即其嵌入的原始指针为空的智能指针）上调用 `operator*`，应该怎么办。放宽心。你可以随心所欲。解引用空指针的结果是未定义的，所以没有“错误”的行为。想抛出异常？尽管抛。想调用 abort（可能通过让 assert 调用失败来实现）？没问题，尽管调用。想遍历内存并将每个字节设置为你的出生日期模 256？那也可以。这不友好，但就语言而言，你完全不受限制。

`operator->` 的情况与 `operator*` 类似，但在考察 `operator->` 之前，让我们先提醒自己调用这个函数的不寻常含义。再次考虑使用指向 Tuple 对象的智能指针的 `editTuple` 函数：

```
void editTuple(DBPtr<Tuple>& pt)
{
    LogEntry<Tuple> entry(*pt);

    do {
        pt->displayEditDialog();
    } while (pt->isValid() == false);
}
```

语句

```
pt->displayEditDialog();
```

被编译器解释为：

```
(pt.operator->())->displayEditDialog();
```

这意味着，无论 `operator->` 返回什么，对其应用成员选择运算符（`->`）必须是合法的。因此，`operator->` 只能返回两样东西之一：指向对象的原始指针，或另一个智能指针对象。大多数时候，你会想要返回一个普通的原始指针。在这种情况下，你可以这样实现 `operator->`：

```
template<class T>
T* SmartPtr<T>::operator->() const
{
    perform "smart pointer" processing;
    return pointee;
}
```

这样做可以正常工作。因为这个函数返回一个指针，通过 `operator->` 进行的虚函数调用将按预期工作。

