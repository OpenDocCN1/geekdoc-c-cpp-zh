

## 32.4.6 search()

search() 和 search_n() 算法在另一个序列中查找一个序列作为子序列：

| Algorithm | Description |
|---|---|
| p=search(b,e,b2,e2) | p 指向 [b:e) 中第一个使得 [p:p+(e-b)) 等于 [b2:e2) 的 p |
| p=search(b,e,b2,e2,f) | p 指向 [b:e) 中第一个使得 [p:p+(e-b)) 等于 [b2:e2) 的 p，使用 f 进行元素比较 |
| p=search_n(b,e,n,v) | p 指向 [b:e) 中第一个元素，使得 [p:p+n) 中的每个元素的值均为 v |
| p=search_n(b,e,n,v,f) | p 指向 [b:e) 中第一个元素，使得对 [p:p+n) 中的每个元素 q 都有 f(q,v) |

search() 算法在其第一个序列中查找第二个序列作为子序列。如果找到该第二个序列，则返回第一个序列中第一个匹配元素的迭代器。和往常一样，序列的末尾用于表示“未找到”。例如：

```
string quote("Why waste time learning, when ignorance is instantaneous?");
bool in_quote(const char* s)
{
    auto p = search(quote.begin(),quote.end(),s.begin(),s.end()); // find s in quote
    return p!=quote.end();
}
void g()
{
    bool b1 = in_quote("learning"); // b1 = true
    bool b2 = in_quote("lemming"); // b2 = false
}
```

因此，search() 是一个用于在所有序列中查找子字符串的通用算法。使用 find() 或 binary_search() (§32.2.6) 来查找单个元素。

## 32.5 修改序列算法

修改算法（也称为变异序列算法）可以（并且通常会）修改其参数序列的元素。

| Algorithm | Description |
|---|---|
| p=transform(b,e,out,f) | 将 op(*p1) 应用于 [b:e) 中的每个 p1，将结果写入 [out:out+(e-b)) 中对应的 q；p = out+(e-b) |
| p=transform(b,e,b2,out,f) | 将 op(*p1,*p2) 应用于 [b:e) 中 p1 的每个元素以及 [b2:b2+(e-b)) 中对应的 p2，将结果写入 [out:out+(e-b)) 中对应的 q；p = out+(e-b) |

令人困惑的是，transform() 不一定会更改其输入。相反，它生成一个基于用户提供的操作对其输入进行转换的输出。transform() 的单输入序列版本可以这样定义：

```cpp
template<class In, class Out, class Op>
Out transform(In first, In last, Out out, Op op)
{
    while (first!=last)
        *res++ = op(*first++);
    return res;
}
```

输出序列可以与输入序列相同：

```cpp
void toupper(string& s) // remove case
{
    transform(s.begin(),s.end(),s.begin(),toupper);
}
```

这确实转换了输入 s。

### 32.5.1 copy()

copy() 算法族将元素从一个序列复制到另一个序列。以下各节列出了 copy() 与其他算法（例如 replace_copy() (§32.5.3)）组合的版本。

| Signature | Description |
|---|---|
| p=copy(b,e,out) | 将 [b:e) 中的所有元素复制到 [out:p)；p=out+(e-b) |
| p=copy_if(b,e,out,f) | 将 [b:e) 中满足 f(x) 的元素 x 复制到 [out:p) |
| p=copy_n(n,b,out) | 将 [b:b+n) 中的前 n 个元素复制到 [out:p)；p=out+n |
| p=copy_backward(b,e,out) | 将 [b:e) 中的所有元素复制到 [out:p)，从最后一个元素开始；p=out+(e-b) |
| p=move(b,e,out) | 将 [b:e) 中的所有元素移动到 [out:p)；p=out+(e-b) |
| p=move_backward(b,e,out) | 将 [b:e) 中的所有元素移动到 [out:p)，从最后一个元素开始；p=out+(e-b) |

复制算法的目标不必是容器。任何可以由输出迭代器（§38.5）描述的对象都可以。例如：

```cpp
void f(list<Club>& lc, ostream& os)
{
    copy(lc.begin(),lc.end(),ostream_iterator<Club>(os));
}
```

读取序列时，需要一对描述起始和结束位置的迭代器。写入时，只需要一个描述写入位置的迭代器。但是，必须小心不要写入超出目标末尾。确保不这样做的一种方法是根据需要使用插入迭代器（§33.2.2）来增长目标。例如：

```cpp
void f(const vector<char>& vs, vector<char>& v)
{
    copy(vs.begin(),vs.end(),v.begin()); // might overwrite end of v
    copy(vs.begin(),vs.end(),back_inserter(v)); // add elements from vs to end of v
}
```

输入序列和输出序列可以重叠。当序列不重叠或输出序列的末尾在输入序列中时，我们使用 copy()。

我们使用 copy_if() 仅复制满足某些条件的元素。例如：

```cpp
void f(list<int>& bin, int n, ostream& os)
{
    copy_if(bin.begin(),bin.end(),
           ostream_iterator<int>(os),
           [](int x) { return x%n; });
}
```

另请参阅 remove_copy_if()。

### 32.5.2 unique()

unique() 算法从序列中删除相邻的重复元素：

| | unique 家族 (iso.25.3.9) |
|---|---|
| p=unique(b,e) | 移动 [b:e) 中的元素，使得 [b:p) 没有相邻重复项 |
| p=unique(b,e,f) | 移动 [b:e) 中的元素，使得 [b:p) 没有相邻重复项；f(*, p-1) 定义“重复” |
| p=unique_copy(b,e,out) | 将 [b:e) 复制到 [out:p)，不复制相邻重复项 |
| p=unique_copy(b,e,out,f) | 将 [b:e) 复制到 [out:p)，不复制相邻重复项；f(*, p-1) 定义“重复” |

unique() 和 unique_copy() 算法消除相邻的重复值。例如：

```cpp
void f(list<string>& ls, vector<string>& vs)
{
    ls.sort(); // sort list (§31.4.2)
    unique_copy(ls.begin(),ls.end(),back_inserter(vs));
}
```

这将 ls 复制到 vs，在此过程中消除重复项。我使用 sort() 使相等字符串相邻。

与其他标准算法一样，unique() 在迭代器上操作。它不知道这些迭代器指向哪个容器，因此无法修改该容器。它只能修改元素的值。这意味着 unique() 不会以我们天真地期望的方式从其输入序列中消除重复项。因此，这不会在 vector 中消除重复项：

```cpp
void bad(vector<string>& vs) // warning: doesn’t do what it appears to do!
{
    sort(vs.begin(),vs.end()); // sort vector
    unique(vs.begin(),vs.end()); // eliminate duplicates (no it doesn’t!)
}
```

相反，unique() 将唯一元素移向序列的前部（头部），并返回指向唯一元素子序列末尾的迭代器。例如：

```cpp
int main()
{
    string s="abbcccde";
    auto p = unique(s.begin(),s.end());
    cout << s << ' ' << p-s.begin() << '\n';
}
```

产生：

abcde 5

即，p 指向第二个 c（也就是重复项中的第一个）。

可能（但无法）删除元素的算法通常有两种形式：一种是“普通”版本，以类似 unique() 的方式重新排序元素；另一种是 _copy 版本，以类似 unique_copy() 的方式生成新序列。

要从容器中消除重复项，必须显式地将其缩小：

```cpp
template<class C>
void eliminate_duplicates(C& c)
{
    sort(c.begin(),c.end()); // sort
    auto p = unique(c.begin(),c.end()); // compact
    c.erase(p,c.end()); // shrink
}
```

我同样可以写成 c.erase(unique(c.begin(),c.end()),c.end())，但我不认为这种简洁性能提高可读性或可维护性。

### 32.5.3 remove() 和 replace()

remove() 算法将元素“移除”到序列末尾：

| Signature | Description |
| :--- | :--- |
| `p=remove(b,e,v)` | 从 [b,e) 中移除值为 v 的元素，使得 [b:p) 变为满足 !(*q==v) 的元素 |
| `p=remove_if(b,e,f)` | 从 [b,e) 中移除元素 *q，使得 [b:p) 变为满足 f(*q) 的元素 |
| `p=remove_copy(b,e,out,v)` | 将 [b,e) 中满足 !(*q==v) 的元素复制到 [out:p) |
| `p=remove_copy_if(b,e,out,f)` | 将 [b,e) 中满足 f(*q) 的元素复制到 [out:p) |
| `reverse(b,e)` | 反转 [b,e) 中元素的顺序 |
| `p=reverse_copy(b,e,out)` | 将 [b,e) 以逆序复制到 [out:p) |

replace() 算法为选定元素赋予新值：

| replace (§iso.25.3.5) | |
|---|---|
| replace(b,e,v,v2) | 将 [b,e) 中满足 *p==v 的元素 *p 替换为 v2 |
| replace_if(b,e,f,v2) | 将 [b,e) 中满足 f(*p) 的元素 *p 替换为 v2 |
| p=replace_copy(b,e,out,v2) | 将 [b,e) 复制到 [out,p)，将满足 *p==v 的元素替换为 v2 |
| p=replace_copy_if(b,e,out,f,v2) | 将 [b,e) 复制到 [out,p)，将满足 f(*p,v) 的元素替换为 v2 |

这些算法无法更改其输入序列的大小，因此即使是 remove() 也会保持其输入序列的大小不变。与 unique() 类似，它通过将元素向左移动来“移除”。例如

```cpp
string s ("*CamelCaseIsUgly=");
cout << s << '\n'; // "CamelCaseIsUgly"
auto p = remove(s.begin(),s.end(),'*');
copy(s.begin(),p,ostream_iterator<char>(cout)); // CamelCasesUgly
cout << s << '\n'; // CamelCasesUgly*
```

### 32.5.4 rotate(), random_shuffle(), 和 partition()

rotate()、random_shuffle() 和 partition() 算法提供了在序列中移动元素的系统方法：

| rotate() (§iso.25.3.11) | |
|---|---|
| p=rotate(b,m,e) | 左旋转元素：将 [b,e) 视为一个圆圈，第一个元素紧跟在最后一个元素之后；将 *(b+i) 移动到 (*(b+(i+e-m))%(e-b))；注意：b 移动到 m；p=b+(e-m) |
| p=rotate_copy(b,m,e,out) | 将 [b,e) 复制到旋转后的序列 [out:p) |

rotate()（以及 shuffle 和 partition 算法）执行的元素移动是使用 swap() 完成的。

| random_shuffle() (§iso.25.3.12) | |
|---|---|
| random_shuffle(b,e) | 使用默认随机数生成器打乱 [b,e) 的元素 |
| random_shuffle(b,e,f) | 使用随机数生成器 f 打乱 [b,e) 的元素 |
| shuffle(b,e,f) | 使用均匀随机数生成器 f 打乱 [b,e) 的元素 |

洗牌算法打乱其序列的方式很像我们洗一副牌。也就是说，洗牌后，元素的顺序是随机的，其中“随机”由随机数生成器产生的分布定义。

默认情况下，random_shuffle() 使用均匀分布随机数生成器打乱其序列。也就是说，它选择序列元素的一个排列，使得每个

