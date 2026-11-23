

> 注意 双分派实际上是多分派的一种特例，其中行为取决于两个或多个对象的运行时类型。在实践中，双分派（即基于恰好两个对象的运行时类型来选择行为）通常就足够了。

## 尝试 #1：暴力法

实现一个行为取决于两个不同对象运行时类型的方法，最直接的方式是以其中一个对象的视角出发，使用一系列 if/else 结构来检查另一个对象的类型。例如，你可以在每个从 Animal 派生的类中实现一个名为 eats() 的方法，它将另一个动物作为参数。该方法在基类中声明为纯虚函数，如下所示：

```cpp
class Animal
{
public:
    virtual bool eats(const Animal& prey) const = 0;
};
```

每个派生类都实现 eats() 方法，并根据参数的类型返回相应的值。几个派生类的 eats() 实现如下。请注意，Dinosaur 避免使用一系列 if/else 结构，因为——根据作者的说法——恐龙什么都吃：

```cpp
bool Bear::eats(const Animal& prey) const
{
    if (typeid(prey) == typeid(Bear)) {
        return false;
    } else if (typeid(prey) == typeid(Fish)) {
        return true;
    } else if (typeid(prey) == typeid(Dinosaur)) {
        return false;
    }
    return false;
}
```

```cpp
bool Fish::eats(const Animal& prey) const
{
    if (typeid(prey) == typeid(Bear)) {
        return false;
    } else if (typeid(prey) == typeid(Fish)) {
        return true;
    } else if (typeid(prey) == typeid(Dinosaur)) {
        return false;
    }
    return false;
}
```

```cpp
bool Dinosaur::eats(const Animal& prey) const
{
    return true;
}
```

这种暴力法是可行的，并且对于少量类来说，它可能是最直接的技术。然而，有几个原因可能会让你想要避免这种方法：

- 面向对象编程（OOP）的纯粹主义者通常不赞成显式查询对象的类型，因为这暗示设计缺乏适当的面向对象结构。
- 随着类型数量的增长，此类代码可能会变得混乱且重复。
- 这种方法并不强制派生类考虑新类型。例如，如果你添加了 Donkey，Bear 类仍然可以编译，但当被要求吃 Donkey 时会返回 false，尽管大家都知道熊吃驴。

## 尝试 #2：带重载的单一多态

你可以尝试使用带重载的多态来绕过所有层叠的 if/else 结构。与其给每个类一个接受 Animal 引用的 eats() 方法，为什么不为 Animal 的每个派生类重载该方法呢？基类定义如下：

```cpp
class Animal
{
    public:
        virtual bool eats(const Bear&) const = 0;
        virtual bool eats(const Fish&) const = 0;
        virtual bool eats(const Dinosaur&) const = 0;
};
```

由于基类中的方法是纯虚函数，每个派生类都被迫为每种其他 Animal 类型实现行为。例如，Bear 类包含以下方法：

```cpp
class Bear : public Animal
{
    public:
        virtual bool eats(const Bear&) const override { return false; }
        virtual bool eats(const Fish&) const override { return true; }
        virtual bool eats(const Dinosaur&) const override { return false; }
};
```

这种方法起初看起来可行，但实际上只解决了一半的问题。为了在 Animal 上调用正确的 eats() 方法，编译器需要知道被吃动物的编译时类型。以下调用会成功，因为吃动物和被吃动物的编译时类型都已知：

```cpp
Bear myBear;
Fish myFish;
cout << myBear.eats(myFish) << endl;
```

缺失的部分是，该解决方案仅在一个方向上是多态的。你可以通过 Animal 引用访问 myBear，并且会调用正确的方法：

```cpp
Bear myBear;
Fish myFish;
Animal& animalRef = myBear;
cout << animalRef.eats(myFish) << endl;
```

然而，反过来则不成立。如果你将 Animal 引用传递给 eats() 方法，将会得到编译错误，因为没有接受 Animal 的 eats() 方法。编译器无法在编译时确定调用哪个版本。以下示例无法编译：

```cpp
Bear myBear;
Fish myFish;
Animal& animalRef = myFish;
cout << myBear.eats(animalRef) << endl; // BUG! No method Bear::eats(Animal)
```

由于编译器需要知道在编译时将调用 eats() 方法的哪个重载版本，因此这个解决方案不是真正的多态。例如，如果你正在遍历 Animal 引用数组并将每个引用传递给 eats() 调用，它将无法工作。

## 尝试 #3：双分派

双分派技术是解决多类型问题的真正多态解决方案。在 C++ 中，多态是通过在派生类中重写方法来实现的。在运行时，方法会根据对象的实际类型来调用。前面的单一多态尝试之所以失败，是因为它试图使用多态来确定调用方法的哪个重载版本，而不是使用多态来确定在哪个类上调用方法。

首先，专注于一个单一的派生类，例如 Bear 类。该类需要一个具有以下声明的方法：

```cpp
virtual bool eats(const Animal& prey) const override;
```

双分派的关键是基于对参数的方法调用来确定结果。假设 Animal 类有一个名为 eatBy() 的方法，它接受一个 Animal 引用作为参数。如果当前 Animal 被传入的对象吃掉，则该方法返回 true。有了这样的方法，eats() 的定义就变得非常简单：

```cpp
bool Bear::eats(const Animal& prey) const
{
    return prey.eatBy(*this);
}
```

乍一看，这个解决方案似乎为单一多态方法增加了另一层方法调用。毕竟，每个派生类仍然需要为 Animal 的每个派生类实现一个 eatBy() 版本。然而，有一个关键区别。多态发生了两次！当你在 Animal 上调用 eats() 方法时，多态决定了你是调用 Bear::eats()、Fish::eats() 还是其他方法。当你调用 eatBy() 时，多态再次决定调用哪个类的方法版本。它会在猎物对象的运行时类型上调用 eatBy()。请注意，*this 的运行时类型始终与编译时类型相同，以便编译器可以为参数（在此例中为 Bear）调用 eatBy() 的正确重载版本。

以下是使用双分派的 Animal 层次结构的类定义。请注意，需要前置类声明，因为基类使用派生类的引用：

```cpp
// forward declarations
class Fish;
class Bear;
class Dinosaur;
```

```cpp
class Animal
{
    public:
        virtual bool eats(const Animal& prey) const = 0;

        virtual bool eatenBy(const Bear&) const = 0;
        virtual bool eatenBy(const Fish&) const = 0;
        virtual bool eatenBy(const Dinosaur&) const = 0;
};
```

```cpp
class Bear : public Animal
{
    public:
        virtual bool eats(const Animal& prey) const override;

        virtual bool eatenBy(const Bear&) const override;
        virtual bool eatenBy(const Fish&) const override;
        virtual bool eatenBy(const Dinosaur&) const override;
};
```

```cpp
// The definitions for the Fish and Dinosaur classes are identical to the
// Bear class, so they are not shown here.
```

实现如下。请注意，每个 Animal 派生类以相同的方式实现 eats() 方法，但无法将其提取到基类中。原因是，如果你尝试这样做，编译器将不知道调用 eatenBy() 方法的哪个重载版本，因为 *this 将是一个 Animal，而不是特定的派生类。方法重载解析是根据对象的编译时类型确定的，而不是其运行时类型。

```cpp
bool Bear::eats(const Animal& prey) const { return prey.eatBy(*this); }
bool Bear::eatenBy(const Bear&) const { return false; }
bool Bear::eatenBy(const Fish&) const { return false; }
bool Bear::eatenBy(const Dinosaur&) const { return true; }

bool Fish::eats(const Animal& prey) const { return prey.eatBy(*this); }
bool Fish::eatenBy(const Bear&) const { return true; }
bool Fish::eatenBy(const Fish&) const { return true; }
bool Fish::eatenBy(const Dinosaur&) const { return true; }

bool Dinosaur::eats(const Animal& prey) const { return prey.eatBy(*this); }
bool Dinosaur::eatenBy(const Bear&) const { return false; }
bool Dinosaur::eatenBy(const Fish&) const { return false; }
bool Dinosaur::eatenBy(const Dinosaur&) const { return true; }
```

双分派是一个需要一点时间才能习惯的概念。我建议你摆弄这段代码，以适应该概念及其实现。

## 混入类

第 5 章和第 10 章介绍了使用多重继承构建 *混入类* 的技术。混入类为现有层次结构中的类添加一小段额外行为。你通常可以通过类名来识别混入类，类名以 "-able" 结尾，例如 Clickable、Drawable、Printable 或 Lovable。

