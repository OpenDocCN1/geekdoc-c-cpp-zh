
### 32.4.6 search()

search() 和 search_n() 算法将一个序列作为另一个序列的子序列来查找：

| 查找序列（§iso.25.2.13） | |
|---|---|
| `p=search(b,e,b2,e2)` | `p` 指向 `[b:e)` 中第一个 `p`，使得 `[p:p+(e2-b2))` 等于 `[b2:e2)` |
| `p=search(b,e,b2,e2,f)` | `p` 指向 `[b:e)` 中第一个 `p`，使得 `[p:p+(e2-b2))` 等于 `[b2:e2)`，使用 `f` 进行元素比较 |
| `p=search_n(b,e,n,v)` | `p` 指向 `[b:e)` 的第一个元素，使得 `[p:p+n)` 的每个元素都具有值 `v` |
| `p=search_n(b,e,n,v,f)` | `p` 指向 `[b:e)` 的第一个元素，使得对于 `[p:p+n)` 中的每个元素 `*q`，都有 `f(*q,v)` |

search() 算法将其第二个序列作为第一个序列的子序列来查找。如果找到该第二个序列，则返回指向第一个序列中第一个匹配元素的迭代器。通常，使用序列末尾表示“未找到”。例如：

```cpp
string quote = "Why waste time learning, when ignorance is instantaneous?";

bool in_quote(const string& s)
{
    auto p = search(quote.begin(), quote.end(), s.begin(), s.end()); // find s in quote
    return p != quote.end();
}

void g()
{
    bool b1 = in_quote("learning");    // b1 = true
    bool b2 = in_quote("lemming");    // b2 = false
}
```

因此，search() 是一个有用的算法，用于将子字符串查找推广到所有序列。如果要查找单个元素，请使用 find() 或 binary_search()（§32.6）。

## 32.5 修改序列算法

修改算法（也称为变更序列算法）可以（而且经常）修改其参数序列的元素。

| transform（§iso.25.3.4） | |
|---|---|
| `p=transform(b,e,out,f)` | 对 `[b:e)` 中的每个 `*p` 应用 `*q=f(*p)`，写入 `[out:out+(e-b))` 中对应的 `*q`；`p=out+(e-b)` |
| `p=transform(b,e,b2,out,f)` | 对 `[b:e)` 中的每个元素 `*p1` 和 `[b2:b2+(e-b))` 中对应的 `*p2` 应用 `*q=f(*p1,*p2)`，写入 `[out:out+(e-b))` 中对应的 `*q`；`p=out+(e-b)` |

有些令人困惑的是，`transform()` 不一定会改变其输入。相反，它会基于用户提供的操作生成一个作为输入变换结果的输出。单输入序列版本的 `transform()` 可以定义如下：

```cpp
template<class In, class Out, class Op>
Out transform(In first, In last, Out res, Op op)
{
    while (first != last)
        *res++ = op(*first++);
    return res;
}
```

输出序列可以与输入序列相同：

```cpp
void toupper(string& s) // remove case
{
    transform(s.begin(), s.end(), s.begin(), toupper);
}
```

这确实会变换输入 `s`。

### 32.5.1 `copy()`

`copy()` 系列算法将元素从一个序列复制到另一个序列。以下各节列出了 `copy()` 与其他算法组合的版本，例如 `replace_copy()`（§32.5.3）。

**copy 系列（§iso.25.3.1）**

| | |
|---|---|
| `p=copy(b,e,out)` | 将 [`b:e`] 中的所有元素复制到 `[out;p)`：`p=out+(e-b)` |
| `p=copy_if(b,e,out,f)` | 将 [`b:e`] 中满足 `f(x)` 的元素 `x` 复制到 `[out:p)` |
| `p=copy_n(b,n,out)` | 将 [`b:b+n`) 中的前 `n` 个元素复制到 `[out;p)`：`p=out+n` |
| `p=copy_backward(b,e,out)` | 将 [`b:e`] 中的所有元素复制到 `[out,p)`，从其最后一个元素开始；`p=out+(e-b)` |
| `p=move(b,e,out)` | 将 [`b:e`] 中的所有元素移动到 `[out;p)`：`p=out+(e-b)` |
| `p=move_backward(b,e,out)` | 将 [`b:e`] 中的所有元素移动到 `[out,p)`，从其最后一个元素开始；`p=out+(e-b)` |

复制算法的目标不必是容器。任何可以用输出迭代器（§38.5）描述的东西都可以。例如：

```cpp
void f(list<Clob>& lc, ostream& os)
{
    copy(lc.begin(), lc.end(), ostream_iterator<Clob>(os));
}
```

要读取序列，我们需要一对迭代器来描述起始位置和结束位置。要写入，我们只需要一个描述写入位置的迭代器。但是，我们必须注意不要写到目标末尾之外。确保不这样做的一种方法是使用插入器（§33.2.2）按需扩展目标。例如：

```cpp
void f(const vector<char>& vs, vector<char>& v)
{
    copy(vs.begin(), vs.end(), v.begin());        // might overwrite end of v
    copy(vs.begin(), vs.end(), back_inserter(v)); // add elements from vs to end of v
}
```

输入序列和输出序列可能重叠。当序列不重叠，或者输出序列的末尾位于输入序列中时，我们使用 copy()。

我们使用 copy_if() 仅复制满足某些条件的元素。例如：

```cpp
void f(list<int>& ld, int n, ostream& os)
{
    copy_if(ld.begin(), ld.end(),
            ostream_iterator<int>(os),
            [](int x) { return x > n; });
}
```

另请参见 remove_copy_if()。

### 32.5.2 unique()

unique() 算法移除序列中的相邻重复元素：

| unique 系列（§iso.25.3.9） | |
|---|---|
| `p=unique(b,e)` | 移动 `[b:e)` 中的元素，使得 `[b:p)` 没有相邻重复项 |
| `p=unique(b,e,f)` | 移动 `[b:e)` 中的元素，使得 `[b:p)` 没有相邻重复项；`f(p,*(p+1))` 定义“重复” |
| `p=unique_copy(b,e,out)` | 将 `[b:e)` 复制到 `[out:p)`；不复制相邻重复项 |
| `p=unique_copy(b,e,out,f)` | 将 `[b:e)` 复制到 `[out:p)`；不复制相邻重复项；`f(p,*(p+1))` 定义“重复” |

unique() 和 unique_copy() 算法消除相邻重复值。例如：

```cpp
void f(list<string>& ls, vector<string>& vs)
{
    ls.sort();                    // list sort (§31.4.2)
    unique_copy(ls.begin(), ls.end(), back_inserter(vs));
}
```

这会将 ls 复制到 vs，并在过程中消除重复项。我使用 sort() 使相等字符串相邻。

与其他标准算法一样，unique() 对迭代器进行操作。它不知道这些迭代器指向哪个容器，因此无法修改该容器。它只能修改元素的值。这意味着 unique() 不会像我们可能天真预期的那样从其输入序列中消除重复项。因此，这不会消除 vector 中的重复项：

```cpp
void bad(vector<string>& vs)        // warning: doesn't do what it appears to do!
{
    sort(vs.begin(), vs.end());      // sort vector
    unique(vs.begin(), vs.end());    // eliminate duplicates (no it doesn't)
}
```

相反，`unique()` 将唯一元素移向序列的前端（头部），并返回指向唯一元素子序列末尾的迭代器。例如：

```cpp
int main()
{
    string s = "abbcccdde";

    auto p = unique(s.begin(), s.end());
    cout << s << ' ' << p - s.begin() << '\n';
}
```

产生

```text
abbcccdde 5
```

也就是说，`p` 指向第二个 `e`（即重复项中的第一个）。

可能移除元素（但无法移除）的算法通常有两种形式：“普通”版本以类似 `unique()` 的方式重新排序元素，`_copy` 版本以类似 `unique_copy()` 的方式生成新序列。

要从容器中消除重复项，我们必须显式缩小它：

```cpp
template<class C>
void eliminate_duplicates(C& c)
{
    sort(c.begin(), c.end());            // sort
    auto p = unique(c.begin(), c.end()); // compact
    c.erase(p, c.end());                 // shrink
}
```

我也可以等价地写成 `c.erase(unique(c.begin(),c.end()),c.end())`，但我认为这种简洁无助于提高可读性或可维护性。

### 32.5.3 remove() and replace()

`remove()` 算法将元素“移除”到序列末尾：

| `remove (§iso.25.3.8)` | |
|---|---|
| `p=remove(b,e,v)` | 从 `[b:e)` 中移除值为 `v` 的元素，使得 `[b:p)` 变为满足 `!(q==v)` 的元素 |
| `p=remove_if(b,e,f)` | 从 `[b:e)` 中移除元素 `q`，使得 `[b:p)` 变为满足 `!f(q)` 的元素 |
| `p=remove_copy(b,e,out,v)` | 将 `[b:e)` 中满足 `!(q==v)` 的元素复制到 `[out:p)` |
| `p=remove_copy_if(b,e,out,f)` | 将 `[b:e)` 中满足 `!f(q)` 的元素复制到 `[out:p)` |
| `reverse(b,e)` | 反转 `[b:e)` 中元素的顺序 |
| `p=reverse_copy(b,e,out)` | 以相反顺序将 `[b:e)` 复制到 `[out:p)` |

`replace()` 算法为选定元素赋新值：
