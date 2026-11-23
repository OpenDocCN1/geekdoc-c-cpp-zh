

当 `myFile` 实例超出作用域时，其析构函数被调用，文件会自动关闭。

使用 RAII 类时有一个需要注意的重要陷阱。你可能会不小心写出一条语句，以为它在某个作用域内正确创建了一个 RAII 实例，但实际上它创建的是一个临时对象，该对象在语句执行完毕后立即销毁。例如，下面的语句正确地使用了 `File` RAII 类：

```
File myFile { std::fopen("input.txt", "r") };

```

不过，你可能会不小心忘记给 RAII 实例命名，如下所示：

```
File { std::fopen("input.txt", "r") };

```

这条语句创建了一个临时 `File` 实例，该实例在语句结束时立即销毁。编译器不会对此发出任何警告或错误。为避免这种情况，你应该使用 `[[nodiscard]]` 属性标记 RAII 类的构造函数。例如：

```
[[nodiscard]] explicit File(std::FILE* file) : m_file{ file } {}

```

经过此更改，创建 `File` 实例而不给它命名会触发类似下面的编译器警告：

```
warning C4834: discarding return value of function with 'nodiscard' attribute

```

当然，使用 `File` RAII 类时，你大概率不会忘记给它命名，因为你很可能想对打开的文件做些什么。不过，有时你需要在某个作用域中创建一个 RAII 类的实例，而无需再直接与该实例交互，例如互斥锁。让我们来看一个使用标准库中 RAII 类 `std::unique_lock` 的示例（参见第 27 章，“使用 C++ 进行多线程编程”）。下面的代码片段展示了 `unique_lock` 的正确用法。我最初没有使用统一初始化语法来初始化 `unique_lock`，但会在后续讨论中回到这一点。

```
class Foo
{
public:
    void setData()
    {
        unique_lock<mutex> lock(m_mutex); // ...
    }
private:
    mutex m_mutex;
};

```

`setData()` 成员函数使用 `unique_lock` RAII 类来构造一个局部 `lock` 对象，该对象锁定 `m_mutex` 数据成员，并在函数结束时自动解锁该互斥量。

不过，因为在定义 `lock` 变量后你并没有直接使用它，所以很容易犯下如下错误：

```
unique_lock<mutex>(m_mutex);

```

在这段代码中，你不小心忘记给 `unique_lock` 命名。这段代码可以编译，但它并没有按你的预期工作！它实际上声明了一个名为 `m_mutex` 的局部变量（隐藏了 `m_mutex` 数据成员），并使用 `unique_lock` 的默认构造函数对其进行初始化。结果是 `m_mutex` 数据成员没有被锁定！不过，如果警告级别设置得足够高，编译器会发出警告，类似于：

```
warning C4458: declaration of "m_mutex" hides class member
```

如果使用如下的统一初始化语法，编译器不会生成“隐藏类成员”警告，但它也不会按你的意图工作。下面的代码在 `m_mutex` 上创建了一个临时锁，但由于它是临时的，锁会在该语句结束时立即释放。

```
unique_lock<mutex> { m_mutex };
```

最近，有些编译器确实会像我在 file_RAII 示例中建议的那样，将 `unique_lock` 构造函数标记为 `[[nodiscard]]`。其中一个编译器是 Visual C++ 2022。如果你使用这样的编译器，上述语句会生成一个警告，指出构造函数的返回值被丢弃了。

此外，你还可能在传递的参数名中拼写错误，例如如下所示：

```
unique_lock<mutex>(m);
```

在这里，你既忘记给锁命名，又在参数名中拼写错误。这段代码只是声明了一个名为 `m` 的局部变量，并使用 `unique_lock` 的默认构造函数对其进行初始化。编译器甚至不会生成警告，除非可能会警告 `m` 是一个未引用的局部变量。不过，在这种情况下，如果你使用如下的统一初始化语法，编译器会报错，抱怨未声明的标识符 `m`：

```
unique_lock<mutex> { m };
```

> **警告** 请务必始终为你的 RAII 实例命名！此外，我建议不要在 RAII 类中包含默认构造函数。这可以避免这里讨论的一些问题。

## 双重分派

双重分派是一种为多态概念增加额外维度的技术。如第 5 章“使用类进行设计”中所述，多态允许程序在运行时根据类型确定行为。例如，你可以有一个带有 move() 成员函数的 Animal 类。所有动物都会移动，但移动方式不同。move() 成员函数为 Animal 的每个派生类定义，以便在运行时为相应的动物调用或分派到适当的成员函数，而无需在编译时知道动物的类型。第 10 章解释了如何使用虚成员函数来实现这种运行时多态。

不过，有时你需要一个成员函数根据两个对象的运行时类型（而非仅一个对象）来表现行为。例如，假设你想向 Animal 类添加一个成员函数，如果动物吃掉另一只动物则返回 true，否则返回 false。决策基于两个因素：进食动物的类型和被吃动物的类型。不幸的是，C++ 没有提供基于多个对象运行时类型选择行为的语言机制。仅靠虚成员函数不足以建模此场景，因为它们仅根据接收对象的运行时类型来确定成员函数或行为。

有些面向对象语言提供了根据两个或多个对象的运行时类型在运行时选择成员函数的能力。他们称此特性为多重分派。在 C++ 中没有核心语言特性来支持多重分派，但你可以使用双重分派技术，它提供了一种使函数对多个对象虚拟的方法。

> **注意** 双重分派实际上是多分派的一种特例，其中行为取决于两个或多个对象的运行时类型。在实践中，基于恰好两个对象的运行时类型选择行为的双重分派通常就足够了。

## 尝试 #1：暴力法

实现一个其行为取决于两个不同对象运行时类型的成员函数最直接的方法是，以其中一个对象的视角出发，使用一系列 if/else 结构来检查另一个对象的类型。例如，你可以在从 Animal 派生的每个类中实现一个名为 eats() 的成员函数，该函数将另一只动物作为参数。

该成员函数在基类中声明为纯虚函数，如下所示：

```
class Animal
{
public:
    virtual bool eats(const Animal& prey) const = 0;
};
```

每个派生类都实现 eats() 成员函数，并根据参数的类型返回相应的值。下面是几个派生类中 eats() 的实现。请注意，TRex 避免使用任何 if 语句，因为——根据作者的说法——霸王龙像任何食肉恐龙一样，什么都吃。

```
bool Bear::eats(const Animal& prey) const
{
    if (typeid(prey) == typeid(Fish)) { return true; }
    return false;
}
```

```
bool Fish::eats(const Animal& prey) const
{
    if (typeid(prey) == typeid(Fish)) { return true; }
    return false;
}
```

```
bool TRex::eats(const Animal& prey) const
{
    return true;
}
```

这种暴力法是可行的，并且对于少量类来说可能是最直接的技术。然而，有几个原因可能会让你想要避免这种方法。

- 面向对象编程（OOP）纯粹主义者通常不赞成显式查询对象的类型，因为这意味着设计缺乏适当的面向对象结构。
- 随着类型数量的增长，此类代码可能会变得混乱且重复。
- 这种方法不强制派生类考虑新类型。例如，如果你添加了 Donkey，Bear 类仍然可以编译，但当被要求吃 Donkey 时会返回 false，尽管大家都知道熊吃驴。熊会拒绝吃驴，因为没有显式检查 Donkey 的 else if 语句。

## 尝试 #2：带重载的单一多态

你可以尝试使用带重载的多态来规避所有层叠的 if/else 结构。与其给每个类一个接受 Animal 引用的 eats() 成员函数，为什么不为 Animal 的每个派生类重载该成员函数呢？基类定义将如下所示：

```
class Animal
{
public:
    virtual bool eats(const Bear&) const = 0;
    virtual bool eats(const Fish&) const = 0;
    virtual bool eats(const TRex&) const = 0;
};
```

由于成员函数在基类中是纯虚函数，每个派生类都被迫为每种其他 Animal 类型实现行为。例如，Bear 类包含以下成员函数：

```
class Bear : public Animal
{
public:
    bool eats(const Bear&) const override { return false; }
    bool eats(const Fish&) const override { return true; }
    bool eats(const TRex&) const override { return false; }
};
```

这种方法起初看起来可行，但实际上只解决了一半的问题。要在 Animal 上调用正确的 eats() 成员函数，编译器需要知道被吃动物的编译时类型。以下调用将成功，因为吃动物和被吃动物的编译时类型都已知：

```
Bear myBear;
Fish myFish;
printIn("Bear eats fish? {}*", myBear.eats(myFish));
```

缺失的部分是，该解决方案仅在一个方向上是多态的。你可以通过 Animal 引用访问 myBear，并且会调用正确的成员函数：

```
Animal& animalRef { myBear };
printIn("Bear eats fish? {}*", animalRef.eats(myFish));
```

