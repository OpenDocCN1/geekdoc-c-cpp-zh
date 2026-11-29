

```cpp
void f(vector<Predicate>& v1, vector<int>& v2)
{
  auto p1 = find(v1.begin(),v1.end(),pred);    // find element with the value pred
  auto p2 = find_if(v2.begin(),v2.end(),pred);  // count elements for which pred() returns true
}
```

作为参数传递给算法的一些操作旨在修改它们所应用的元素（例如，某些传递给 **for_each()** 的操作（§32.4.1）），但大多数是谓词（例如，用于 **sort()** 的比较对象）。除非另有说明，否则应假定传递给算法的策略参数不应修改元素。特别地，不要试图通过谓词修改元素：

```cpp
int n_even(vector<int>& v)                   // don’t do this
{
  // count the number of even values in v

  return find_if(v.begin(),v.end(),[](int& x) {++; return x&1; });
}
```

通过谓词修改元素会掩盖正在做的事情。如果你真的很狡猾，甚至可以修改序列（例如，使用正在被迭代的容器的名称插入或删除元素），从而使迭代失败（很可能以晦涩的方式失败）。为避免意外，你可以通过 **const 引用** 向谓词传递参数。

类似地，谓词不应携带会改变其操作含义的状态。算法的实现可能会复制谓词，而我们通常不希望同一个谓词对同一个值的重复使用产生不同的结果。传递给算法的一些函数对象，例如随机数生成器，确实会携带可变状态。除非你非常确定某个算法不会复制，否则应将函数对象参数的可变状态保存在另一个对象中，并通过指针或引用访问它。

对指针元素使用 **==** 和 **<** 操作很少适合 STL 算法：它们比较的是机器地址，而不是所指向的值。特别地，不要使用默认的 **==** 和 **<** 对 C 风格字符串容器进行排序或搜索（§32.6）。

### 32.3.1 复杂度

与容器（§31.3）一样，算法的复杂度由标准规定。大多数算法是线性的，为 **O(n)**，其中 **n** 是某个值，通常表示输入序列的长度。

| O(1) | swap(), iter_swap() |
|---|---|
| O(log(n)) | lower_bound(), upper_bound(), equal_range(), binary_search(), push_heap(), pop_heap() |
| O(n-log(n)) | inplace_merge()（最坏情况）, stable_partition()（最坏情况）, sort(), stable_sort(), partial_sort(), partial_sort_copy(), sort_heap() |
| O(n·n) | find_end(), find_first_of(), search(), search_n() |
| O(n) | 其余全部 |

一如既往，这些是渐近复杂度，你必须知道 **n** 衡量的是什么，才能对其含义有所了解。例如，如果 **n**=**3**，二次算法可能是最佳选择。每次迭代的开销可能差异巨大。例如，遍历列表可能比遍历向量慢得多，尽管两种情况的复杂度都是线性的（**O(n)**）。复杂度度量不能替代常识和实际的时间测量；它们只是确保代码质量的众多工具之一。

## 32.4 非修改序列算法

非修改算法只是读取其输入序列中元素的值；它不会重新排列序列，也不会改变元素的值。通常，用户提供给算法的操作也不会改变元素的值；它们往往是谓词（谓词不得修改其参数）。

### 32.4.1 for_each()

最简单的算法是 **for_each()**，它只是将一个操作应用于序列中的每个元素：

| for_each (§iso.25.2.4) |  |
|---|---|
| **f=for_each(b,e,f)** | 对 **[b:e]** 中的每个 **x** 执行 f(x)；返回 **f** |

尽可能优先使用更具体的算法。

传递给 **for_each()** 的操作可以修改元素。例如：

```cpp
void increment_all(vector<int>& v) // increment each element of v
{
  for_each(v.begin(),v.end(), [](int& x){++x;});
}
```

### 32.4.2 序列谓词

| **序列谓词**（§iso.25.2.1） |  |
|---|---|
| **all_of(b,e,f)** | 对 **[b:e]** 中的所有 **x**，f(x) 是否为真？ |
| **any_of(b,e,f)** | 对 **[b:e]** 中的任意 **x**，f(x) 是否为真？ |
| **none_of(b,e,f)** | 对 **[b:e]** 中的所有 **x**，f(x) 是否为假？ |

例如：

```cpp
vector<double> scale(const vector<double>& val, const vector<double>& div)
{
  assert(val.size()==div.size());
  assert(all_of(div.begin(),div.end(), [](double x){ return 0<x; }));

  vector<double> res(val.size());
  for (int i = 0; i<val.size(); ++i)
    res[i] = val[i]/div[i];
  return res;
}
```

当这些序列谓词之一失败时，它不会告诉你是哪个元素导致了失败。

### 32.4.3 count()

| | count（§iso.25.2.9） |
|---|---|
| x=count(b,e,v) | x 是 [b:e) 中满足 v==*p 的元素 *p 的数量 |
| x=count_if(b,e,f) | x 是 [b:e) 中满足 f(*p) 的元素 *p 的数量 |

例如：

```cpp
void f(const string& s)
{
    auto n_space = count(s.begin(),s.end(),' ');
    auto n_whitespace = count_if(s.begin(),s.end(),isspace);
    // ...
}
```

isspace() 谓词（§36.2）让我们可以统计所有空白字符，而不仅仅是空格。

### 32.4.4 find()

find() 算法家族对某个元素或谓词匹配进行线性搜索：

| | find 家族（§iso.25.2.5） |
|---|---|
| p=find(b,e,v) | p 指向 [b:e) 中第一个满足 *p==v 的元素 |
| p=find_if(b,e,f) | p 指向 [b:e) 中第一个满足 f(*p) 的元素 |
| p=find_if_not(b,e,f) | p 指向 [b:e) 中第一个满足 !f(*p) 的元素 |
| p=find_first_of(b,e,b2,e2) | p 指向 [b:e) 中第一个满足 *p==*q 的元素，其中 q 是 [b2:e2) 中的某个元素 |
| p=find_first_of(b,e,b2,e2,f) | p 指向 [b:e) 中第一个满足 f(*p,*q) 的元素，其中 q 是 [b2:e2) 中的某个元素 |
| p=adjacent_find(b,e) | p 指向 [b:e) 中第一个满足 *p==*(p+1) 的元素 |
| p=adjacent_find(b,e,f) | p 指向 [b:e) 中第一个满足 f(*p,*(p+1)) 的元素 |
| p=find_end(b,e,b2,e2) | p 指向 [b:e) 中最后一个 *p，使得 *p==*q，其中 *q 是 [b2:e2) 中的某个元素 |
| p=find_end(b,e,b2,e2,f) | p 指向 [b:e) 中最后一个 *p，使得 f(*p,*q)，其中 *q 是 [b2:e2) 中的某个元素 |

算法 find() 和 find_if() 分别返回指向第一个匹配某个值和第一个匹配某个谓词的元素的迭代器。

```cpp
void f(const string& s)
{
    auto p_space = find(s.begin(),s.end(),' ');
    auto p_whitespace = find_if(s.begin(),s.end(),isspace);
    // ...
}
```

find_first_of() 算法查找另一个序列中的元素在给定序列中首次出现的位置。例如：

```cpp
array<int> x = {1,3,4};
array<int> y = {0,2,3,4,5};

void f()
{
    auto p = find_first_of(x.begin(),x.end(),y.begin(),y.end());    // p = &x[1]
    auto q = find_first_of(p+1,x.end(),y.begin(),y.end());          // q = &x[2]
}
```

迭代器 p 将指向 x[1]，因为 3 是 x 中第一个在 y 中有匹配的元素。类似地，q 将指向 x[2]。

### 32.4.5 equal() 和 mismatch()

equal() 和 mismatch() 算法比较序列对：

| equal() 和 mismatch()（§iso.25.2.11，§iso.25.2.10） | |
|---|---|
| equal(b,e,b2) | 对于 [b:e) 和 [b2:b2+(e-b)) 的所有对应元素，是否都有 v==v2？ |
| equal(b,e,b2,f) | 对于 [b:e) 和 [b2:b2+(e-b)) 的所有对应元素，是否都有 f(v,v2)？ |
| pair(p1,p2)=mismatch(b,e,b2) | p1 指向 [b:e) 中第一个元素，p2 指向 [b2:b2+(e-b)) 中第一个元素，使得 !(p1==p2) 或 p1==e |
| pair(p1,p2)=mismatch(b,e,b2,f) | p1 指向 [b:e) 中第一个元素，p2 指向 [b2:b2+(e-b)) 中第一个元素，使得 !f(p1,p2) 或 p1==e |

mismatch() 查找两个序列中第一对比较不相等的元素，并返回指向这些元素的迭代器。第二个序列未指定结尾；也就是说，没有 last2。相反，它假定第二个序列中的元素数量至少与第一个序列一样多，并使用 first2+(last-first) 作为 last2。这种技术在整个标准库中被广泛使用，在标准库中，序列对用于对元素对进行操作。我们可以这样实现 mismatch()：

```cpp
template<class In, class In2, class Pred = equal_to<Value_type<In>>>
pair<In, In2> mismatch(In first, In last, In2 first2, Pred p={})
{
    while (first != last && p(*first,*first2)) {
        ++first;
        ++first2;
    }
    return {first,first2};
}
```

我使用了标准函数对象 equal_to（§33.4）和类型函数 Value_type（§28.2.1）。

