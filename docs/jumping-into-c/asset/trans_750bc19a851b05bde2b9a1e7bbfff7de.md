

NameAndEmail 运行结束。这非常方便——你不需要做任何特殊的事情来清理类中的任何对象！你真正只需要通过调用 delete 来清理指针（或其他资源，如文件句柄或网络连接）。

顺便说一句，即使你没有为类添加析构函数，编译器也会确保为类的一部分的任何对象运行析构函数。

使用构造函数初始化类并使用析构函数清理类所属内存或其他资源的想法有一个名称：**资源获取即初始化或 RAII**。基本意思是，在 C++ 中，你应该创建类来处理资源，当你创建类时，构造函数应该完成所有初始化，析构函数应该处理所有清理。类的用户不应该需要任何特殊处理。通常，这会导致像上面的 NameAndEmail 类这样的类：两个字符串会自行清理，因此 NameAndEmail 不需要自己手写的析构函数。

## 复制类

我们在重要类相关概念之旅中的第三站是处理类实例的复制。在 C++ 中，创建希望能够复制的新类很常见——例如，你可能会写：

```
LinkedList list_one;
LinkedList list_two;

list_two = list_one;
LinkedList list_three = list_two;
```

在 C++ 中，有两个函数你可以定义来确保这类复制操作正常工作。一个函数是赋值运算符，另一个函数称为拷贝构造函数。我们将先看看赋值运算符，然后再讨论拷贝构造函数。

你可能会问——为什么我需要这些函数，难道它不应该直接就能工作吗？答案是，是的，有时它会直接就能工作；C++ 会为你提供拷贝构造函数和赋值运算符的默认版本。

但是，有些情况下你不能依赖默认版本——有时编译器不够聪明，无法知道你想要什么。例如，拷贝构造函数和赋值运算符的默认版本会对指针执行所谓的**浅拷贝**。浅拷贝是指让第二个指针指向与第一个指针相同的内存。之所以被称为浅拷贝，是因为被指向的内存没有被复制，只复制了指针本身。有时浅拷贝可能没问题，但也存在它会成为问题的情况。

例如，假设我们有 LinkedList 类，并编写如下代码：

```
LinkedList list_one;
LinkedList list_two;

list_one = list_two;
```

问题是默认赋值运算符生成以下代码：

```
list_one.p_head = list_two.p_head;
```

你可以这样可视化它：

![](img/e68e8272f74b9dde8e9c983cc672bfec_277_0.png)

现在我们有两个具有相同指针值的对象，每个对象的析构函数都会尝试释放与该指针关联的内存。

当 list_two 的析构函数运行时，它会删除 list_two.p_head。（list_two 的析构函数先运行，因为析构函数的运行顺序与构造函数相反，而 list_two 的构造函数是第二个运行。）然后 list_one 的析构函数会运行，删除 list_one.p_head。问题是 list_two.p_head 已经被删除了，如果你删除一个指针两次，你的程序就会崩溃！

显然，一旦其中一个析构函数运行，另一个列表就不再可用了！赋值运算符正是处理这类情况的方式。那么让我们看看它应该是什么样子。

## 赋值运算符

当将对象赋值给预先存在的对象时，会调用赋值运算符，例如当你写：

```
list_two = list_one;
```

实现赋值运算符需要少量新语法来定义运算符。幸运的是，它并不太复杂：

```
LinkedList operator=(LinkedList& lhs, const LinkedList& rhs);
```

这看起来很像普通的函数声明——这个函数接受两个参数：一个非 const 的 LinkedList 引用和一个 const 的 LinkedList 引用，并返回一个 LinkedList 的引用。唯一奇怪的地方是函数名：operator=。但这意味着，我们不是在定义一个新函数，而是在定义等号与 LinkedList 类一起使用时的含义。第一个参数是等号的左侧——被赋值的对象——因此它是非 const 的。第二个参数是右侧，是被赋的值（它应该是 const，因为你没有理由修改它，尽管将其设为 const 并非严格要求）：

```
lhs = rhs;
```

返回 LinkedList 引用的原因是为了能够链式赋值：

```
linked_list = lhs = rhs;
```

大多数时候，与其为 operator= 声明一个独立函数，不如将 operator= 函数设为成员函数，以便 operator= 能够访问类的私有字段（而不是像我上面那样声明一个浮动函数）。让我们看看那是什么样子：

```
class LinkedList
{
public:
    LinkedList(); // constructor
    ~LinkedList(); // destructor, notice the tilde
    LinkedList& operator=(const LinkedList& other);

    void insert(int val); // adds a node

private:
    LinkedListNode *_p_head;
};
```

注意少了一个参数：这是因为类的所有成员函数都隐式地将类作为参数。在这种情况下，当类是赋值的左侧时，会使用 operator= 方法。换句话说，在代码：

```
lhs = rhs;
```

operator= 函数在变量 lhs 上被调用。就好像你写了：

```
lhs.operator=(rhs);
```

函数结束后，lhs 将具有与 rhs 相同的值。好了，那么让我们讨论如何为我们的 LinkedList 类编写 operator= 函数。

```
LinkedList& LinkedList::operator=(const LinkedList& other)
{
    // what goes here?
}
```

从上面的讨论中，我们已经知道仅仅复制指针地址是不够的。

我们想要做的是复制整个结构。逻辑是：首先释放我们现有的列表（因为它不再需要），然后复制每个列表节点，以便我们可以拥有两个独立的列表。最后，由于我们需要返回一个值，我们将返回我们正在处理的类的副本。

最后那部分还需要一个新语法——我们需要一种方式来引用当前对象。在 C++ 中，我们可以使用一个特殊变量，称为 this 指针。this 指针是指向类实例的指针。例如，如果你写 list_one.insertElement(2); 那么在 insertElement 内部，你可以使用关键字 this，它指向 list_one。我们还将使用 this 指针为方法增加一些安全性。

```
LinkedList& LinkedList::operator=(const LinkedList& other)
{
    // make sure we aren't assigning to ourselves--we can just ignore
    // that if it happens. Notice that we're using 'this' here to ensure
    // that the other value isn't the same address as our object
    if (this == &other)
    {
        // return this object to keep the chain of assignments alive
        return *this;
    }

    // before copying over the new values, we need to free the old memory
    // since it's no longer used
    delete _p_head;
    _p_head = NULL;

    LinkedListNode *p_itr = other._p_head;
    while (p_itr != NULL)
    {
        insert(p_itr->val);
    }
    return *this;
}
```

关于这个函数的几点说明：首先，请注意我们正在检查自赋值——这通常不是你预期会发生的事情，但没有理由不确保它是安全的。编写如下代码

```
a = a;
```

应该是完全安全的并且不做任何更改。

接下来，我们需要释放与旧列表关联的内存，因为我们已经用完了——通过删除 _p_head 我们可以删除整个列表，就像在析构函数中一样。

最后，我们需要用正确的新值重新填充列表，我们可以通过遍历旧列表并将该列表中的每个元素插入到我们自己的列表中来实现。就这样，我们有了一个可以复制的类！

幸运的是，并非所有类都需要如此复杂的复制。如果你的类中没有任何成员是指针，你可能根本不需要赋值运算符！没错——仁慈且周到的 C++ 会为你提供一个赋值运算符，默认情况下它会通过运行每个元素的赋值运算符（如果它是类对象）或复制其位（如果它是指针或其他值）来复制每个元素。所以如果你的类中没有指针，在大多数情况下你可以依赖默认赋值运算符。一个很好的经验法则是，如果你需要编写自己的析构函数，那么你可能也需要编写自己的赋值运算符。这条规则的原因是，如果你有析构函数，那可能是为了清理一些内存，可能是为了释放一些内存，如果你释放了内存，你需要确保类的副本拥有他们自己的内存副本。

## 拷贝构造函数

还有一个最后的情况需要考虑；如果你想构建一个与另一个对象完全一样的对象会怎样：

