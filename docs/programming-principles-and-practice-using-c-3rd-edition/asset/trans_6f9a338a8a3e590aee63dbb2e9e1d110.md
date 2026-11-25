

## 19.3.1 列表操作

我们需要为列表提供哪些操作？

- 我们为 **vector** 提供的操作（构造函数、size 等）（§18.1.1），但下标运算除外。
- 操作 **insert()**（添加元素）和 **erase()**（移除元素）；**vector** 也具有这些操作（参见 §19.4.2）。
- 可用于引用元素并遍历列表的东西：迭代器。

```
template<Element T>
class List {
  // ... representation and implementation details ...
public:
  // ... constructors, destructor, etc. ...

  class iterator;    // member type: iterator

  iterator begin();  // iterator to first element
  iterator end();    // iterator to one beyond last element

  iterator insert(iterator p, const T& v); // insert v into list after p
  iterator erase(iterator p);              // remove p from the list

  void push_back(const T& v);   // insert v at end
  void push_front(const T& v);  // insert v at front
  void pop_front();             // remove the first element
  void pop_back();              // remove the last element

  T& front();   // the first element
  T& back();    // the last element
};
```

正如我们的 Vector 并非标准库 vector 的完整实现一样，这个 List 也不是标准库 list 的完整定义。这个 List 没有什么问题；它只是不完整。我们的 List 的目的是传达对链表是什么、列表如何实现以及如何使用其关键特性的理解。更多信息请参阅专家级 C++ 书籍。

迭代器是 STL 列表定义的核心。迭代器用于标识插入位置和要移除（擦除）的元素。它们还用于“导航”遍历列表，而不是使用下标运算。这种迭代器的用法与我们在 §16.1.1 和 §17.6 中使用指针遍历数组和 vector 的方式非常相似。这种迭代风格是标准库算法（§21.1）的关键。

为什么不为 List 提供下标运算？我们可以对列表进行下标运算，但这将是一个出奇缓慢的操作：lst[1000] 将涉及从第一个元素开始，然后沿途访问每个链接，直到到达第 1000 个元素。如果我们想这样做，可以自己实现（或使用 advance(); 参见 §19.5.2）。因此，std::list 不提供看似无害的下标运算符 []。

我们将 List 的迭代器类型设为成员（嵌套类），因为没有理由让它成为全局类型。此外，这使我们可以为每个容器的迭代器类型命名为 iterator。在标准库中，我们有 list<T>::iterator、vector<T>::iterator、map<K,V>::iterator 等等。

## 19.3.2 迭代

List 迭代器必须提供 *、++、== 和 !=。由于 std::list 是双向链表，它还提供 -- 用于向列表前方“后向”迭代：

```
template<Element T>
class List<Element>::iterator {
    Link<T>* curr; // current link
public:
    iterator(Link<T>* p) :curr(p) { }

    iterator& operator++() { curr = curr->succ; return *this; } // forward
    iterator& operator--() { curr = curr->prev; return *this; } // backward
    T& operator*() { return curr->val; } // get value (dereference)

    bool operator==(const iterator& b) const { return curr==b.curr; }
    bool operator!=(const iterator& b) const { return curr!=b.curr; }
};
```

这些函数简短、简单，而且显然高效：没有循环，没有复杂表达式，也没有“可疑”的函数调用。如果实现对你来说不清楚，只需快速查看上面的图表。这个 List 迭代器只是带有所需操作的指向链接的指针。请注意，尽管 list<T>::iterator 的实现（代码）与我们用作 vector 和数组迭代器的简单指针截然不同，但操作的含义（语义）是相同的。基本上，List 迭代器为 Link 指针提供了合适的 ++、--、*、== 和 !=。

现在再看看 high()：

```
template<Input_iterator Iter>
Iter high(Iter first, Iter last)
    // return an iterator to the element in [first,last) that has the highest value
{
    Iter high = first;
    for (Iter p = first; p!=last; ++p)
        if (*high < *p)
            high = p;
    return high;
}
```

我们可以对 list 或 List 使用它：

```
void f()
{
    list<int> lt;
    for (int x; cin >> x; )
        lt.push_front(x);
    list<int>::iterator p = high(lt.begin(), lt.end());
    cout << "the highest value was " << *p << '\n';
}
```

在这里，high() 的 iter 参数的“值”是 list<int>::iterator，而 ++、- 和 == 的实现与数组情况相比发生了巨大变化，但含义仍然相同。模板函数 high() 仍然遍历数据（这里是列表）并找到最高值。我们可以在列表中的任何位置插入元素，因此我们使用 push_front() 在前面添加元素，只是为了展示我们可以这样做。我们同样可以使用 push_back()，就像我们对 vector 所做的那样。

> 试试看
> 标准库 vector 不提供 push_front()。为什么呢？为 vector 实现 push_front() 并将其与 push_back() 进行比较。

现在，终于可以问了：“但如果列表为空呢？”换句话说，“如果 lt.begin()==lt.end() 会怎样？”在这种情况下，*p 将是对尾后元素 list::end() 进行解引用的尝试：灾难！或者——可能更糟的是——结果可能是一个随机值，可能被误认为是正确答案。

问题的最后一种表述强烈暗示了解决方案：我们可以通过比较 begin() 和 end() 来测试列表是否为空——事实上，我们可以通过比较任何 STL 序列的开头和结尾来测试它是否为空：

![](img/6af7720f6819df1efc73b9c641320024_571_0.png)

这就是让 end 指向最后一个元素之后一个位置而不是指向最后一个元素本身的更深层原因：空序列不是特例。我们不喜欢特例，因为——按定义——我们必须记住为它们编写特例代码。

```
list<int>::iterator p = high(lt.begin(), lt.end());
if (p==lt.end()) // did we reach the end?
    cout << "The list is empty!";
else
    cout << "the highest value is " << *p << '\n';
```

我们在使用 STL 算法时，系统地使用对 end() 的测试——表示“未找到”。因为标准库提供了列表，我们不会在此深入探讨其实现。相反，我们将简要了解列表的用途（如果你对列表实现细节感兴趣，请参见练习 12–14）。

## 19.4 再次概括 Vector

标准库 vector 具有迭代器成员类型和 begin() 和 end() 成员函数（与 std::list 类似）。然而，我们在 §18.1.1 为我们的 Vector 提供的那些仅返回指针。不同容器要在 STL 泛型编程风格中或多或少地互换使用，究竟需要什么？首先，我们将概述解决方案，然后加以解释：

```
template<Element T, Allocator A = allocator<T>>
class Vector {
    public:
        using size_type = int;
        using value_type = T;
        using iterator = T*;
        using const_iterator = const T*;

        // ...

        iterator begin();
        const_iterator begin() const;
        iterator end();
        const_iterator end() const;

        size_type size();

        // ...
    };
```

using 声明为类型创建别名；也就是说，对于我们的 Vector，iterator 是我们选择用作迭代器的类型 T* 的同义词、另一个名称。现在，对于名为 v 的 Vector，我们可以写：

```
vector<int>::iterator p = find(v.begin(), v.end(),32);
```

和

```
for (vector<int>::iterator p = v.begin(); i < v.size(); ++i)
    cout << v[i] << '\n';
```

要编写这样的代码，我们实际上不需要知道 iterator 和 size_type 命名的具体类型。特别是，由于上述代码是用 iterator 和 size_type 来表达的，它可以与各种标准库容器以及各种具有不同容器类型和迭代器类型表示的系统一起工作。例如，我们可以提供一个带范围检查的迭代器类型（§20.7.2）。size_type 通常是无符号整数类型（PPP2 §25.5.3），但这里为了简单起见，我们使用了 int。为了安全地在有符号和无符号类型之间转换，我们使用 narrow（§7.4.7）。

标准对 list 和其他标准容器也有类似的定义。例如：

```
template<Element T, Allocator A = allocator<T>>
class List {
    public:
        using size_type = int;
        using value_type = T;
```

