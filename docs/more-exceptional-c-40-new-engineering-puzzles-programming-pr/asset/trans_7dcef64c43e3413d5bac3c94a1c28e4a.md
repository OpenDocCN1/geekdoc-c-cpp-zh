

## 给出一个示例。

考虑以下标准算法 find_if() 的实现：

```cpp
// Example 3-1(c): A sample find_if()
template<typename Iter, typename Pred> inline
Iter find_if( Iter first, Iter last, Pred pred )
{
    while( first != last && !pred(*first) )
    {
        ++first;
    }
    return first;
}
```

这个算法的实现按顺序访问范围 [first, last) 中的每个元素，将谓词函数指针或对象 pred 应用于每个元素。如果存在使谓词求值为 true 的元素，find_if() 返回指向第一个此类元素的迭代器。否则，find_if() 返回 last 以表明未找到满足谓词的元素。

我们可以像下面这样将 find_if() 与函数指针谓词一起使用：

```cpp
// Example 3-1(d):
// Using find_if() with a function pointer.
//
bool GreaterThanFive( int i )
{
    return i > 5;
}

bool IsAnyElementGreaterThanFive( vector<int>& v )
{
    return find_if( v.begin(), v.end(), GreaterThanFive )
        != v.end();
}
```

下面是相同的示例，只是使用函数对象而不是自由函数来使用 find_if()：

```cpp
// Example 3-1(e):
// Using find_if() with a function object.
//
class GreaterThanFive : public std::unary_function<int, bool>
{
public:
    bool operator()( int i ) const
    {
        return i > 5;
    }
};

bool IsAnyElementGreaterThanFive( vector<int>& v )
{
    return find_if( v.begin(), v.end(), GreaterThanFive() )
        != v.end();
}
```

在这个示例中，使用函数对象而非自由函数似乎并没有多大好处，是吧？但这很好地引出了我们的其他问题，在这些问题中，函数对象表现出了更大的灵活性。

## 2. 什么时候“有状态”的谓词会有用？举例说明。

接着示例 3-1(d) 和 3-1(e) 的内容，下面是自由函数不太容易做到的事情，除非使用类似静态变量的东西：

```cpp
// Example 3-2(a):
// Using find_if() with a more general function object.
//
class GreaterThan : public std::unary_function<int, bool>
{
public:
    GreaterThan( int value ) : value_( value ) { }
    bool operator()( int i ) const
    {
        return i > value_;
    }

private:
    const int value_;
};

bool IsAnyElementGreaterThanFive( vector<int>& v )
{
    return find_if( v.begin(), v.end(), GreaterThan(5) )
        != v.end();
}
```

这个 GreaterThan 谓词具有成员数据，用于记住一个值，在这里就是它应该将每个元素与之比较的值。你已经可以看出，这个版本比示例 3-1(d) 和 3-1(e) 中的特殊用途代码更易于使用——也更可重用——而其中很大一部分能力来自能够像这样在对象内部存储局部信息。

再进一步，我们最终得到了更加通用的东西：

```cpp
// Example 3-2(b):
// Using find_if() with a fully general function object.
//
template<typename T>
class GreaterThan : public std::unary_function<T, bool>
{
public:
    GreaterThan( T value ) : value_( value ) { }

    bool operator()( const T & t ) const
    {
        return t > value_;
    }

private:
    const T value_;
};

bool IsAnyElementGreaterThanFive( vector<int>& v )
{
    return find_if( v.begin(), v.end(), GreaterThan<int>( 5 ) )
        != v.end();
}
```

所以我们可以看到，使用存储值的谓词会带来一些可用性上的好处。

## 下一步：有状态谓词

示例 3-2(a) 和 3-2(b) 中的谓词都有一个重要属性：副本是等价的。也就是说，如果你复制一个 GreaterThan<int> 对象，它在各方面都与原对象表现相同，可以互换使用。这一点很重要，正如我们将在问题 3 中看到的那样。

有些人尝试编写更进一步的有状态谓词，即在使用过程中发生变化的谓词——也就是说，应用谓词的结果取决于其之前应用的历史。在示例 3-2(a) 和 3-2(b) 中，对象确实携带了一些内部值，但这些值在构造时就固定了；它们不是对象生命周期中可以改变的状态。当我们谈论有状态谓词时，我们主要指的是具有可变状态的谓词，使得谓词对象对随时间发生在它身上的事情敏感，就像一个小型状态机。1

此类有状态谓词的示例出现在书籍中。特别是，人们尝试编写能够跟踪其应用对象的各种信息的谓词。例如，人们提出了能够记住其应用对象的值的谓词，以便执行计算（例如，只要迄今应用对象的值的平均值大于 50，或者总和小于 100，就返回 true，等等）。我们刚刚在项目 2，问题 #3 中看到了这种有状态谓词的一个具体示例：

```cpp
// Example 3-2(c)
// (From Item 2, Example 2-3(b))
//
// Method 2: Write a function object which returns
// true the nth time it's applied, and use
// that as a predicate for remove_if.
//
class FlagNth
{
public:
  FlagNth( size_t n ) : current_(0), n_(n) { }

  template<typename T>
  bool operator()( const T& ) { return ++current_ == n_; }

private:
  size_t current_;
  const size_t n_;
};
```

像上面这样的有状态谓词对其在操作范围内应用于元素的方式敏感。这个特定的谓词既取决于它被应用的次数，也取决于它在范围内应用于元素的顺序（例如，如果与 remove_if() 之类的东西一起使用）。

有状态谓词与非有状态谓词之间的主要区别在于，对于有状态谓词，副本不等价。显然，算法不能复制一个 FlagNth 对象，并将一个对象应用于某些元素，另一个对象应用于其他元素。那根本不会给出预期的结果，因为两个谓词对象会独立更新它们的计数，都无法标记正确的第 n 个元素；每个只能标记它碰巧被应用到的第 n 个元素。

问题是，在示例 3-2(c) 中，方法 2 可能试图以这种方式使用 FlagNth 对象：

```cpp
// Example invocation

... remove_if( v.begin(), v.end(), FlagNth(3) ) ...
```

“看起来合理，我也用过这种技术，”有些人可能会说。“我刚读过一本 C++ 书，演示了这种技术，所以它一定没问题，”有些人可能会说。好吧，事实是，这种技术在你的实现上（或书中出错的作者所使用的实现上）可能碰巧有效，但它不能保证在所有实现上可移植地工作，甚至不能保证在你（或那位作者）当前正在使用的实现的下一个版本上工作。

让我们通过在问题 #3 中更详细地检查 remove_if() 来看看为什么：

## 3. 为了使有状态谓词正确工作，算法需要满足哪些要求？

为了使有状态谓词与算法真正有用，算法通常需要保证关于其使用谓词的两点：

- a) 算法不得复制谓词（也就是说，它应该始终使用给定的同一个对象），以及
- b) 算法必须按某种已知顺序将谓词应用于范围中的元素（通常是从第一个到最后一个）。

不幸的是，标准并不要求标准算法满足这两个保证。尽管有状态谓词出现在书籍中，但在标准与书籍之间的较量中，标准胜出。标准确实为标准算法规定了其他事项，例如性能复杂性和谓词被应用的次数，但特别是，它从未为任何算法指定要求 (a)。

例如，考虑 std::remove_if()：

- a) 标准库实现通常通过 find_if() 来实现 remove_if()，并按值将谓词传递给 find_if()。这会导致谓词表现出意外行为，因为实际传递给 remove_if() 的谓词对象不一定被应用到范围中的每个元素一次。相反，保证被应用到每个元素一次的是谓词对象或其副本。这是因为符合标准的 remove_if() 可以假设谓词的副本是等价的。
- b) 标准要求传递给 remove_if() 的谓词被应用恰好 last - first 次，但没有说明顺序。可以编写一个符合标准的 remove_if() 实现，它不按顺序将谓词应用于元素，虽然这有点令人讨厌。关键是，如果标准没有要求，你就不能可移植地依赖它。

“好吧，”你问道，“难道就没有办法让像 FlagNth 这样的有状态谓词与标准算法可靠地一起工作吗？”不幸的是，答案是否定的。

好了好了，我已经能听到那些使用引用计数技术来解决上述谓词复制问题 (a) 的人发出的抗议声了。是的，你可以共享谓词状态，这样谓词就可以安全地复制而不改变其在应用于对象时的语义。下面的代码使用了这种技术（针对合适的 CountedPtr 模板；后续问题：提供 CountedPtr 的合适实现）：

```cpp
// Example 3-3(a): A (partial) solution
// that shares state between copies.
//
class FlagNthImpl
```

