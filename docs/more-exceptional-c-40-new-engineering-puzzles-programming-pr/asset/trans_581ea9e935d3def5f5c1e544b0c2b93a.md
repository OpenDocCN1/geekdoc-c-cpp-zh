

满足最低要求。我也可以想象这样的情况：ValuePtr 位于一个由某个团队编写并由多个不同团队共享的库中，而 (c) 最终将通过重用和防止重复造轮子来节省整体开发工作量。

## 使用 Traits 增加可扩展性

但如果 Y 有一个虚拟 Clone() 方法呢？它可能看起来是从工厂或某个派生类型的 new 表达式中获取的。正如我们已经看到的，在这种情况下，拥有的 Y 对象可能根本不是 Y 对象，而是 Y 的某个派生类型，将其当作 Y 类型来复制最好的情况会导致对象切片，最坏的情况会使其无法使用。处理此类情况的常用技术是让 Y 提供一个特殊的虚拟 Clone() 成员函数，即使不知道所指向对象的完整类型，也可以制作完整的副本。

如果有人想使用 ValuePtr 来持有这样的对象，而该对象只能使用非拷贝构造函数的函数来复制，那该怎么办？这就是我们最后一个问题的要点。

- c) 允许复制和赋值 ValuePtr，其语义是创建所拥有 Y 对象的副本，如果存在虚拟 Y::Clone() 方法则使用该方法，否则使用 Y 的拷贝构造函数。

在 ValuePtr 模板中，我们不知道所包含的 T 类型到底是什么；我们不知道它是否有一个虚拟 Clone() 函数。因此，我们不知道复制它的正确方法。或者说，我们真的不知道吗？

一个解决方案是应用 C++ 标准库本身广泛使用的一种技术，即 traits。（关于 traits 的更多信息，请参见第 4 条。）要实现基于 traits 的方法，让我们先稍微修改一下示例 31-2(c) 以消除一些冗余。你会注意到，模板构造函数和拷贝构造函数都需要检查源是否已满。让我们把所有这些工作放在一个地方，并创建一个单独的 CreateFrom() 函数来构建新的 T 对象。稍后，我们还会看到这样做的另一个原因。

```cpp
// Example 31-2(d): ValuePtr with copying and
// assignment, Example 31-2(c) with a little
// factoring.
//
template<typename T>
class ValuePtr
{
public:
    explicit ValuePtr( T* p = 0 ) : p_( p ) {}
    ~ValuePtr() { delete p_; }

    T& operator*() const { return *p_; }

    T* operator->() const { return p_; }

    void Swap( ValuePtr& other ) { swap( p_, other.p_ ); }

    ValuePtr( const ValuePtr& other )
        : p_( CreateFrom( other.p_ ) ) { } // changed

    ValuePtr& operator=( const ValuePtr& other )
    {
        ValuePtr temp( other );
        Swap( temp );
        return *this;
    }

    template<typename U>
    ValuePtr( const ValuePtr<U>& other )
        : p_( CreateFrom( other.p_ ) ) { } // changed

    template<typename U>
    ValuePtr& operator=( const ValuePtr<U>& other )
    {
        ValuePtr temp( other );
        Swap( temp );
        return *this;
    }

private:
    //--- new code begin ---------------------------
    template<typename U>
    T* CreateFrom( const U* p ) const
    {
        return p ? new T( *p ) : 0;
    }
    //--- new code end -----------------------------

    template<typename U> friend class ValuePtr;

    T* p_;
};
```

现在，CreateFrom() 为我们提供了一个很好的钩子，用于封装关于复制 T 的不同方式的所有知识。

## 应用 Traits

现在我们可以使用类似下面的方法来应用 traits 技术。请注意，这不是应用 traits 的唯一方式。除了 traits 之外，还有其他方法来处理复制 T 的不同方式。我选择使用一个带有单个静态 Clone() 成员的 traits 类模板，该成员调用执行实际克隆所需的任何内容，可以将其视为一个适配器。这遵循 char_traits 的风格，例如，basic_string 只是将定义字符处理策略的工作委托给 traits 类。（或者，例如，traits 类可以提供 typedef 和其他辅助工具，以便 ValuePtr 模板可以弄清楚该做什么，但仍然需要自己去做。我不喜欢那样，因为感觉像是不必要的责任划分。对于这么简单的事情，为什么要一个地方弄清楚该做什么，而另一个地方去实际做呢？）

```cpp
template<typename T>
class ValuePtr
{
  // ...
};

template<typename U>
T* CreateFrom( const U* p ) const
{
  // the "Do the Right Thing" fix... but how?
  return p ? VPTraits<U>::Clone( p ) : 0;
};
```

我们希望 VPTraits 是一个执行实际克隆工作的模板，其中主模板的 Clone() 实现使用 U 的拷贝构造函数。两点说明：首先，由于 ValuePtr 负责空指针检查，VPTraits::Clone() 不需要执行此操作；其次，如果 T 和 U 不同，此函数只有在 U* 可转换为 T* 时才能编译，以便在 T 为 Base 且 U 为 Derived 时正确处理多态情况。

```cpp
template<typename T>
class VPTraits
{
public:
  static T* Clone( const T* p ) { return new T( *p ); }
};
```

然后，对于任何不想使用拷贝构造的给定 Y，VPTraits 专门化如下。例如，假设某个 Y 有一个虚拟 Y* CloneMe() 函数，某个 Z 有一个虚拟 void CopyTo( Z& ) 函数。然后对 VPTraits<Y> 进行专门化，以让该函数执行克隆：

```cpp
// The most work any user has to do, and it only
// needs to be done once, in one place:
template<>
class VPTraits<Y>
{
public:
  static Y* Clone( const Y* p )
  { return p->CloneMe(); }
};
template<>
class VPTraits<Z>
{
public:
    static Z* Clone( const Z* p )
    { Z* z = new Z; p->CopyTo(*z); return z; }
};
```

这要好得多，因为设计是对修改关闭、对扩展开放的，并且它将适用于未来可能发明的任何风格和签名的 Clone()。Clone() 只需要以其认为合适的任何方式在底层创建对象，唯一可见的结果是指向新对象的指针——这是强封装的又一个好理由。

要将 ValuePtr 与一个在 ValuePtr 编写后几个世纪才发明、其作者早已化为尘土的全新类型 Y 一起使用，Y 的第四千年的用户（或作者）只需一次性专门化 VPTraits，然后在她的代码中随处使用 ValuePtr<T>。这非常简单。而且，如果 Y 没有虚拟 Clone() 函数，Y 的用户（或作者）甚至不需要做那件事，可以直接毫无代价地使用 ValuePtr。

简短的结语：既然 VPTraits 只有一个静态函数模板，为什么要把它做成类模板，而不是仅仅做成函数模板呢？主要动机是出于封装（特别是更好的名称管理）和可扩展性的考虑。我们希望避免用自由函数弄乱全局命名空间。函数模板可以放在 ValuePtr 本身所在的任何命名空间的命名空间作用域中。但即便如此，这也会将其与 ValuePtr 更紧密地耦合，而不是与该命名空间中的其他代码一起使用。Clone() 函数模板可能是我们今天需要的唯一一种 trait，但如果明天需要新的 trait 呢？如果额外的 traits 是函数，我们否则将不得不继续用额外的自由函数弄乱东西。但如果额外的 traits 是 typedef 甚至是类类型呢？VPTraits 为我们提供了一个封装所有这些内容的好地方。

## 带有 Traits 的 ValuePtr

下面是一个结合了克隆 traits 的 ValuePtr 的代码，以及问题 3.3 中的所有先前要求。请注意，与示例 31-2(d) 唯一的区别是一个

- 3. 或者，也可以选择将一个 traits 对象作为额外的 ValuePtr 模板参数 Traits 提供，它默认为 VPTraits<T>，方式与 std::basic_string 相同。

```cpp
template<typename T, typename Traits = VPTraits<T>>
class ValuePtr { ... };
```

这样用户甚至可以在同一个程序中以各种方式拥有不同的 ValuePtr<T> 对象。这种额外的灵活性在这种情况下似乎不太有意义，所以我没有这样做——但要意识到这是可能的。

