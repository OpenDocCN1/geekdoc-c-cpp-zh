

但是，反之不成立。如果将 `Animal` 引用传递给 `eats()` 成员函数，你会得到编译错误，因为没有接受 `Animal` 的 `eats()` 成员函数。编译器无法在编译时确定调用哪个版本。以下示例无法编译：

```
Animal& animalRef { myFish };
println("Bear eats fish? "),
myBear.eats(animalRef); // BUG: No member function Bear::eats(Animal&)
```

因为编译器需要知道在编译时将调用哪个重载版本的 `eats()` 成员函数，这个解决方案不是真正的多态。例如，如果你正在遍历 `Animal` 引用的数组并将每个引用传递给 `eats()` 调用，它就不起作用。

## 尝试 #3：双重分发

_双重分发_ 技术是解决多类型问题的真正多态解决方案。在 C++ 中，多态是通过在派生类中重写成员函数来实现的。在运行时，成员函数根据对象的实际类型来调用。前面的单一多态尝试之所以不起作用，是因为它试图使用多态来确定调用哪个重载版本的成员函数，而不是使用多态来确定在哪个类上调用成员函数。

首先，专注于单个派生类，也许是 `Bear` 类。该类需要一个具有以下声明的成员函数：

```
bool eats(const Animal& prey) const override;
```

双重分发的关键是根据对参数的成员函数调用来确定结果。假设 `Animal` 类有一个名为 `eatenBy()` 的成员函数，它接受一个 `Animal` 引用作为参数。如果当前 `Animal` 被传入的对象吃掉，该成员函数返回 `true`。有了这样的成员函数，`eats()` 的定义就变得简单了：

```
bool Bear::eats(const Animal& prey) const
{
    return prey.eatenBy(*this);
}
```

乍一看，这个解决方案似乎为单一多态成员函数增加了另一层成员函数调用。毕竟，每个派生类仍然需要为 `Animal` 的每个派生类实现一个 `eatenBy()` 版本。然而，有一个关键区别。多态发生了两次！当你在 `Animal` 上调用 `eats()` 成员函数时，多态决定你是调用 `Bear::eats()`、`Fish::eats()` 还是其他版本。当你调用 `eatenBy()` 时，多态再次决定调用哪个类的成员函数版本。它在 `prey` 对象的运行时类型上调用 `eatenBy()`。请注意，`this` 的运行时类型始终与编译时类型相同，以便编译器可以为参数（在此例中为 `Bear`）调用正确的 `eatenBy()` 重载版本。

以下是使用双重分发的 `Animal` 层次结构的类定义。前置类声明是必要的，因为基类使用派生类的引用。请注意，每个 `Animal` 派生类以相同的方式实现 `eats()` 成员函数，但无法将其提取到基类中。原因是，如果你尝试这样做，编译器将不知道调用哪个重载版本的 `eatenBy()` 成员函数，因为 *this 将是一个 `Animal`，而不是特定的派生类。成员函数重载解析是根据对象的编译时类型确定的，而不是其运行时类型。

```
// Forward declarations.
class Fish;
class Bear;
class TRex;

class Animal
{
public:
    virtual bool eats(const Animal& prey) const = 0;

    virtual bool eatenBy(const Bear&) const = 0;
    virtual bool eatenBy(const Fish&) const = 0;
    virtual bool eatenBy(const TRex&) const = 0;
};

class Bear : public Animal
{
public:
    bool eats(const Animal& prey) const override { return prey.eatenBy(*this); }

    bool eatenBy(const Bear&) const override { return false; }
    bool eatenBy(const Fish&) const override { return false; }
    bool eatenBy(const TRex&) const override { return true; }
};

class Fish : public Animal
{
public:
    bool eats(const Animal& prey) const override { return prey.eatenBy(*this); }

    bool eatenBy(const Bear&) const override { return true; }
    bool eatenBy(const Fish&) const override { return true; }
    bool eatenBy(const TRex&) const override { return true; }
};

class TRex : public Animal
{
public:
    bool eats(const Animal& prey) const override { return prey.eatenBy(*this); }

    bool eatenBy(const Bear&) const override { return false; }
    bool eatenBy(const Fish&) const override { return false; }
    bool eatenBy(const TRex&) const override { return true; }
};
```

双重分发是一个需要花些时间习惯的概念。我建议你摆弄这段代码，以熟悉该概念及其实现。

## 混入类

第 5 章和第 6 章“为复用而设计”介绍了混入类。它们回答了“这个类还能做什么？”这个问题，答案通常以“able”结尾。例如 Clickable、Drawable、Printable、Lovable 等等。混入类是一种可以在不承诺完全 is-a 关系的情况下向类添加功能的方法。在 C++ 中有几种实现混入类的技术。本节将探讨以下内容：

- 使用多重继承
- 使用类模板
- 使用 CRTP
- 使用 CRTP 和“推导 this”

### 使用多重继承

本节将探讨如何使用多重继承技术来设计、实现和使用混入类。

### 设计混入类

混入类包含其他类可以复用的实际代码。单个混入类实现一个定义明确的功能片段。例如，你可能有一个名为 Playable 的混入类，它被混入到某些类型的媒体对象中。该混入类可以包含与计算机声音驱动程序通信的大部分代码。通过混入该类，媒体对象将免费获得该功能。

在设计混入类时，你需要考虑添加什么行为，以及它是否属于对象层次结构或单独的类。使用前面的示例，如果所有媒体类都可播放，基类应从 Playable 派生，而不是将 Playable 类混入所有派生类中。如果只有某些媒体类可播放且它们分散在层次结构中，那么混入类是有意义的。

混入类特别有用的一种情况是：类在一个轴上组织成层次结构，但在另一个轴上也包含相似之处。例如，考虑一个在网格上进行的战争模拟游戏。每个网格位置可以包含一个具有攻击和防御能力以及其他特征的 Item。有些物品，例如 Castle，是静止的。其他物品，例如 Knight 或 PlottingCastle，可以在网格中移动。在最初设计对象层次结构时，你可能会得到类似图 32.1 的东西，它根据攻击和防御能力组织类。

图 32.1 中的层次结构忽略了某些类包含的移动功能。围绕移动构建层次结构将导致类似图 32.2 的结构。

当然，图 32.2 的设计抛弃了图 32.1 的所有组织。一名优秀的面向对象程序员该怎么办？

假设你采用第一个层次结构，围绕攻击者和防御者组织，你需要一种方法将移动纳入考虑。一种可能性是，尽管只有部分派生类支持移动，你可以向 Item 基类添加一个 `move()` 成员函数。默认实现不执行任何操作，但某些派生类将重写 `move()` 以实际更改其在网格上的位置。

![](img/1e3dba313b3eae12647163eeefc3f762_1223_0.png)

# 图 32.1

![](img/1e3dba313b3eae12647163eeefc3f762_1223_1.png)

# 图 32.2

另一种方法是编写一个 `Movable` 混入类。图 32.1 中优雅的层次结构可以保留，但层次结构中的某些类除了从其父类派生外，还将从 `Movable` 派生。图 32.3 显示了这种设计。

![](img/1e3dba313b3eae12647163eeefc3f762_1223_2.png)

# 图 32.3

还有一种方法是扁平化层次结构，根本不使用运行时多态。相反，当你需要以多态方式处理类型子集时，可以使用静态多态和/或类型擦除。本文不再进一步讨论这些方法。

