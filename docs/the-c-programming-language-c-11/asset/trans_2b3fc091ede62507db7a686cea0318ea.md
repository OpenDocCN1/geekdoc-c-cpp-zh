

```cpp
void f(vector<int>& v, list<char>& lst)
{
    v.rbegin()[3] = 7;        // OK: random-access iterator
    lst.rbegin()[3] = '4';    // error: bidirectional iterator doesn't support []
    (*next(lst.rbegin(), 3)) = '4';  // OK
}
```

我使用 next() 来移动迭代器，因为（像 [] 一样）+ 不适用于双向迭代器，例如 list<char>::iterator。

反向迭代器允许我们以反向查看序列的方式使用算法。例如，要查找序列中元素的最后一次出现，可以将 find() 应用于其反向序列：

```
auto ri = find(v.rbegin(), v.rend(), val);  // last occurrence
```

请注意，C::reverse_iterator 与 C::iterator 不是同一类型。因此，如果我想使用反向序列编写 find_last() 算法，就必须决定返回哪种类型的迭代器：

```
template<typename C, typename Val>
auto find_last(C& c, Val v) -> decltype(c.begin())    // use C's iterator in the interface
{
    auto ri = find(c.rbegin(), c.rend(), v);
    if (ri == c.rend()) return c.end();              // use c.end() to indicate "not found"
    return prev(ri.base());
}
```

对于 reverse_iterator，ri.base() 返回一个指向 ri 所指位置之后一个位置的迭代器。因此，要获得指向与反向迭代器 ri 相同元素的迭代器，我必须返回 ri.base()-1。然而，我的容器可能是 list，其迭代器不支持 - 运算，因此我改用 prev()。

```
template<typename C, typename Val>
auto find_last(C& c, Val v) -> decltype(c.begin())
{
    for (auto p = c.rbegin(); p != c.rend(); ++p)      // view sequence in reverse order
        if (*p == v) return --p.base();                // use c.end() to indicate "not found"
    return c.end();
}
```

使用（正向）迭代器向后搜索的等效代码是：

```
template<typename C, typename Val>
auto find_last(C& c, Val v) -> decltype(c.begin())
{
    for (auto p = c.end(); p != c.begin(); )           // search backward from end
        if (*--p == v) return p;                       // use c.end() to indicate "not found"
    return c.end();
}
```

与之前的 find_last() 定义一样，此版本至少需要一个双向迭代器。

## 33.2.2 插入迭代器

通过迭代器向容器中输出意味着迭代器所指元素之后的元素可能被覆盖。这意味着可能发生溢出并导致内存损坏。例如：

```
void f(vector<int>& vi)
{
    fill_n(vi.begin(), 200, 7); // assign 7 to vi[0]..[199]
}
```

如果 vi 的元素少于 200 个，我们就麻烦了。

在 <iterator> 中，标准库以插入迭代器的形式提供了解决方案：向其写入时，插入迭代器会将新元素插入序列，而不是覆盖现有元素。例如：

```
void g(vector<int>& vi)
{
    fill_n(back_inserter(vi), 200, 7); // add 200 7s to the end of vi
}
```

通过插入迭代器向元素写入时，迭代器会插入其值，而不是覆盖所指向的元素。因此，每次通过插入迭代器向容器写入一个值时，容器就会增长一个元素。插入迭代器既简单高效，又非常有用。

有三种插入迭代器：

- insert_iterator 使用 insert() 在所指元素之前插入。
- front_insert_iterator 使用 push_front() 在序列的第一个元素之前插入。
- back_insert_iterator 使用 push_back() 在序列的最后一个元素之后插入。

插入迭代器通常通过调用辅助函数来构造：

| 构造 | 说明 |
|---|---|
| ii = inserter(c, p) | ii 是指向容器 c 中 p 的 insert_iterator |
| ii = back_inserter(c) | ii 是指向容器 c 中 back() 的 back_insert_iterator |
| ii = front_inserter(c) | ii 是指向容器 c 中 front() 的 front_insert_iterator |

传递给 inserter() 的迭代器必须是容器中的迭代器。对于序列容器，这意味着它必须是双向迭代器（以便可以在其前面插入）。例如，不能使用 inserter() 来创建用于向 forward_list 插入的迭代器。对于关联容器，该迭代器仅用作插入位置的提示，正向迭代器（例如 unordered_set 提供的迭代器）也是可以接受的。

插入迭代器是一个输出迭代器：

| 操作 | 说明 |
|---|---|
| insert_iterator p(c, q); | 容器 c 的迭代器，指向 q；q 必须指向 c 内部 |
| insert_iterator p(q); | 拷贝构造函数：p 是 q 的副本 |
| p = q | 拷贝赋值：p 是 q 的副本 |
| p->move(q) | 移动赋值：p 指向 q 所指的内容 |

| 操作 | 说明 |
|---|---|
| ++p | 使 p 指向下一个元素；值为 p 的新值 |
| p++ | 使 p 指向下一个元素；值为 p 的旧值 |
| *p = x | 在 p 之前插入 x |
| *p++ = x | 在 p 之前插入 x，然后递增 p |

front_insert_iterator 和 back_insert_iterator 的区别在于它们的构造函数不需要迭代器。例如：

```
vector<string> v;
back_insert_iterator<> p;
```

不能通过插入迭代器进行读取。

## 33.2.3 移动迭代器

移动迭代器是一种从所指元素读取时执行移动而非复制的迭代器。我们通常使用辅助函数从另一个迭代器创建移动迭代器：

| 构造函数 | 说明 |
|---|---|
| mp = make_move_iterator(p) | mp 是指向与 p 相同元素的 move_iterator；p 必须是输入迭代器 |

移动迭代器具有与其源迭代器相同的操作。例如，如果移动迭代器 p 是由双向迭代器创建的，可以执行 --p。移动迭代器的 operator*() 只是返回指向所指元素的右值引用（§7.7.2）：std::move(q)。例如：

```
vector<string> read_strings(istream&);
auto vs = read_strings(cin);        // I get some strings

vector<string> vs2;
copy(vs.begin(), vs2);              // I copy strings from vs into vs2

vector<string> vs3;
copy(vs2.make_move_iterator(back_inserter(vs3))); // I move strings from vs2 into vs3
```

这假设已经定义了 std::copy() 的容器版本。

## 33.3 范围访问函数

在 <iterator> 中，标准库为容器提供了非成员 begin() 和 end() 函数：

| 函数 | 说明 |
|---|---|
| p = begin(c) | p 是 c 的第一个元素的迭代器；c 是内置数组或具有 c.begin() |
| p = end(c) | p 是 c 的尾后一个位置的迭代器；c 是内置数组或具有 c.end() |

这些函数非常简单：

```
template<typename C>
auto begin(C& c) -> decltype(c.begin());
template<typename C>
auto begin(const C& c) -> decltype(c.begin());
template<typename C>
auto end(C& c) -> decltype(c.end());
template<typename C>
auto end(const C& c) -> decltype(c.end());
template<typename T, size_t N>
auto begin(T (&array)[N]) -> T*; // for built-in arrays
template<typename T, size_t N>
auto end(T (&array)[N]) -> T*;
```

这些函数被范围-for 语句（§9.5.1）使用，但当然也可以由用户直接使用。例如：

```
template<typename Cont>
void print(Cont& c)
{
    for(auto p=begin(c); p!=end(c); ++p)
        cout << *p << '\n';
}
void f()
{
    vector<int> v {1,2,3,4,5};
    print(v);
    int a[] {1,2,3,4,5};
    print(a);
}
```

如果我说 c.begin() 和 c.end()，则调用 print(a) 将会失败。

当 #include <iterator> 时，具有成员 begin() 和 end() 的用户定义容器会自动获得非成员版本。要为不具有这些成员的容器 My_container 提供非成员 begin() 和 end()，我需要编写类似这样的代码：

```
template<typename T>
Iterator<My_container<T>> begin(My_container<T>& c)
{
    return Iterator<My_container<T>>{&c[0]}; // iterator to first element
}
template<typename T>
Iterator<My_container<T>> end(My_container<T>& c)
{
    return Iterator<My_container<T>>{&c[0]+c.size()}; // iterator to last element
}
```

