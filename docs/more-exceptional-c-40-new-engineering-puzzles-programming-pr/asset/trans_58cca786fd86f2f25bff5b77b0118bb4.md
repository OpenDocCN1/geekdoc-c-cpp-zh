

所以，如果两个选项在设计和实现上所需的精力差不多，且清晰度和可维护性也差不多，就优先考虑可扩展性。这条建议*并非*旨在给你一张通行证，让你过度设计、过度设计本应是简单的系统；我们已经太常这么做了。然而，这条建议鼓励你做的不仅仅是解决眼前的问题，当稍加思考能让你发现你正在解决的问题其实是更一般问题的特例时，就应该这样做。这一点尤其正确，因为为可扩展性而设计通常隐含着为封装而设计。

### 准则

优先考虑封装。关注点分离。

尽可能地，一段代码——函数或类——应该只了解并负责一件事。

可以说，最好的一点是，方法 A 体现了良好的关注点分离。了解输入/输出源和接收器可能差异的代码，与了解如何实际执行工作的代码是分开的。这种分离也使代码的意图更清晰，更易于人类阅读和理解。良好的关注点分离是良好工程的第二个标志，我们将在这些条目中反复看到。

## 条目 2：谓词，第 1 部分：remove() 移除什么

难度：4

本条目让你测试标准算法技能。标准库算法 remove() 实际上做什么，你又该如何编写一个泛型函数来仅移除容器中的第三个元素？

- 1. std::remove() 算法做什么？请具体说明。
- 2. 编写代码，从 std::vector<int> 中移除所有等于 3 的值。
- 3. 你团队中的一位程序员编写了以下替代代码片段，用于移除容器中的第 n 个元素。

```
// Method 1: Write a special-purpose
// remove_nth algorithm.
template<typename FwdIter>
FwdIter remove_nth(FwdIter first, FwdIter last, size_t n)
{
    /* ... */
}
```

```
// Method 2: Write a function object which returns
// true the nth time it's applied, and use
// that as a predicate for remove_if.

class FlagNth
{
public:
    FlagNth( size_t n ) : current_(0), n_(n) { }

template<typename T>
bool operator()( const T& ) { return ++current_ == n_; }

private:
    size_t      current_;
    const size_t n_;
};

// Example invocation
... remove_if( v.begin(), v.end(), FlagNth(3) ) ...
```

- a) 实现方法 1 中缺失的部分。
- b) 哪种方法更好？为什么？讨论任一方案可能存在的问题。

## 解答

## remove() 移除什么

- 1. std::remove() 算法做什么？请具体说明。

标准算法 remove() 不会从容器中物理移除对象；remove() 完成其操作后，容器的大小保持不变。相反，remove() 会将“未移除”的对象前移，以填充被移除对象留下的空隙，在末尾为每个被移除的对象留下一个“死”对象。最后，remove() 返回一个指向第一个“死”对象的迭代器，或者如果没有对象被移除，remove() 返回 end() 迭代器。

例如，考虑一个包含以下九个元素的 vector<int> v：

- 1 2 3 1 2 3 1 2 3

假设你使用了以下代码来尝试从容器中移除所有 3：

```
// Example 2-1
//
remove( v.begin(), v.end(), 3 ); // subtly wrong
```

会发生什么？答案大致如下：

![](img/f51baeab982efeb9138d200070538a86_22_0.png)

需要移除三个对象，其余对象被复制以填充空隙。容器末尾的对象可能保留其原始值（1 2 3），也可能不保留；不要依赖这一点。再次注意，容器的大小保持不变。

如果你想知道为什么 remove() 是这样工作的，最基本的原因是 remove() 作用于迭代器范围，而不是容器，并且不存在这样的迭代器操作：‘将此迭代器指向的元素从其所在的容器中移除。’要做到这一点，我们必须直接访问容器。有关 remove() 的更多信息，另请参阅 Andrew Koenig 在 [Koenig99] 中对此主题的详细论述。

- 2. 编写代码，从 std::vector<int> 中移除所有等于 3 的值。

以下是一行代码来完成此操作，其中 v 是一个 vector<int>：

```
// Example 2-2: Removing 3's from a vector<int> v
// erase( remove( v.begin(), v.end(), 3 ), v.end() );
```

对 remove( v.begin(), v.end(), 3 ) 的调用完成实际工作，并返回指向第一个“死”元素的迭代器。从该点到 v.end() 调用 erase() 可移除死元素，使 vector 仅包含未移除的对象。

- 3. 你团队中的一位程序员编写了以下替代代码片段，用于移除容器中的第 n 个元素。

```
// Example 2-3(a)
// Method 1: Write a special-purpose
// remove_nth algorithm.
// template<typename FwdIter>
FwdIter remove_nth( FwdIter first, FwdIter last, size_t n )
{
    /* ... */
}
```

```
// Example 2-3(b)
// Method 2: Write a function object which returns
// true the nth time it's applied, and use
// that as a predicate for remove_if.
class FlagNth
{
public:
    FlagNth( size_t n ) : current_(0), n_(n) { }
    template<typename T>
    bool operator()( const T& ) { return ++current_ == n_; }
private:
    size_t      current_;
    const size_t n_;
};
// Example invocation
... remove_if( v.begin(), v.end(), FlagNth(3) ) ...
```

- a) 实现方法 1 中缺失的部分。

人们经常提出与以下代码具有相同错误的实现。你也犯了吗？

```
// Example 2-3(c): Can you see the problem(s)?
//
template<typename FwdIter>
FwdIter remove_nth( FwdIter first, FwdIter last, size_t n )
{
    for( ; n > 0; ++first, --n )
    {
        if( first != last )
        {
            FwdIter dest = first;
            return copy( ++first, last, dest );
        }
    }
    return last;
}
```

示例 2-3(c) 中有一个问题，而这个问题有两个方面：

- 1. 正确的前提条件：我们不要求 n <= distance( first, last )，因此初始循环可能会将 first 移过 last，此时 [first,last) 不再是有效的迭代器范围。如果是这样，在函数的其余部分，就会发生糟糕的事情。

- 2. 效率：假设我们决定记录（并测试！）一个前提条件，即 n 对给定范围有效，作为解决问题 #1 的方法。那么我们仍然应该完全摒弃迭代器前进循环，而直接编写 advance( first, n )。标准的迭代器 advance() 算法已经了解迭代器类别，并会针对随机访问迭代器自动优化。特别是，对于随机访问迭代器，它将以常数时间执行，而不是其他迭代器所需的线性时间。

以下是一个合理的实现：

```
// Example 2-3(d): Solving the problems
//
// Precondition:
//   - n must not exceed the size of the range
//
template<typename FwdIter>
FwdIter remove_nth( FwdIter first, FwdIter last, size_t n )
{
  // Check precondition. Incurs overhead in debug mode only.
  assert( distance( first, last ) >= n );

  // The real work.
  advance( first, n );
  if( first != last )
  {
    FwdIter dest = first;
    return copy( ++first, last, dest );
  }
  return last;
}
```

- b) 哪种方法更好？为什么？讨论任一方案可能存在的问题。

方法 1 有两个优势：

- 1. 它是正确的。

- 2. 它可以利用迭代器特性，具体来说是迭代器类别，因此对于随机访问迭代器可以表现得更好。

方法 2 有相应的劣势，我们将在本迷你系列的第二部分中详细分析。

## 条目 3：谓词，第 2 部分：状态问题

难度：7

承接条目 2 中的介绍，我们现在来考察“有状态”的谓词。它们是什么？何时有用？它们与标准容器和算法的兼容性如何？

- 1. 什么是谓词，它们在 STL 中如何使用？给出一个示例。
- 2. “有状态”谓词何时有用？给出示例。
- 3. 为了使有状态谓词正确工作，对算法有什么要求？

## 解答

## 一元和二元谓词

- 1. 什么是谓词，它们在 STL 中如何使用？

谓词是指向函数的指针，或者是函数对象（提供函数调用运算符 operator()() 的对象），它对关于对象的问题给出是/否答案。许多算法使用谓词来对其操作的每个元素做出决定，因此谓词 pred 在以下使用方式下应能正确工作：

```
// Example 3-1(a): Using a unary predicate
//
if( pred( *first ) )
{
    /* ... */
}
```

从这个示例可以看出，pred 应返回一个可以作为真值测试的值。注意，谓词只能通过解引用的迭代器使用 const 函数。

有些谓词是二元的——也就是说，它们接受两个对象（通常是解引用的迭代器）作为参数。这意味着二元谓词 bpred 在以下使用方式下应能正确工作：

```
// Example 3-1(b): Using a binary predicate
//
if( bpred( *first1, *first2 ) )
{
    /* ... */
}
```

