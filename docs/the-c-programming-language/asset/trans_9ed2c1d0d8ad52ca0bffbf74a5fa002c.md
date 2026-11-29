
```cpp
vector<int> v (3,1,4,2);
list<double> lst (0.5,1.5,2.2,2.5);    // lst is in order
sort(v.begin(),v.end());               // put v in order

vector<double> v2;
merge(v.begin(),v.end(),lst.begin(),lst.end(),back_inserter(v2));  // merge v and lst into v2
for (double x : v2)
    cout << x << " ";
```

关于插入器，参见 §33.2.2。输出为：

0.5, 1, 1.5, 2, 2, 2.5, 3, 4.

## 32.6.3 集合算法

这些算法将序列视为一组元素，并提供基本的集合操作。输入序列应当是已排序的，输出序列也是已排序的。

| 集合算法（§iso.25.4.5） | |
|---|---|
| `includes(b,e,b2,e2)` | [b:e) 的所有元素是否也都在 [b2:e2) 中？ |
| `includes(b,e,b2,e2,f)` | 使用 f 进行比较，[b:e) 的所有元素是否也都在 [b2:e2) 中？ |
| `p=set_union(b,e,b2,e2,out)` | 构造一个有序序列 [out:p)，其元素位于 [b:e) 或 [b2:e2) 中 |
| `p=set_union(b,e,b2,e2,out,f)` | 构造一个有序序列 [out:p)，其元素位于 [b:e) 或 [b2:e2) 中，使用 f 进行比较 |
| `p=set_intersection(b,e,b2,e2,out)` | 构造一个有序序列 [out:p)，其元素同时位于 [b:e) 和 [b2:e2) 中 |
| `p=set_intersection(b,e,b2,e2,out,f)` | 构造一个有序序列 [out:p)，其元素同时位于 [b:e) 和 [b2:e2) 中，使用 f 进行比较 |
| `p=set_difference(b,e,b2,e2,out)` | 构造一个有序序列 [out:p)，其元素位于 [b:e) 中但不在 [b2:e2) 中 |
| `p=set_difference(b,e,b2,e2,out,f)` | 构造一个有序序列 [out:p)，其元素位于 [b:e) 中但不在 [b2:e2) 中，使用 f 进行比较 |
| `p=set_symmetric_difference(b,e,b2,e2,out)` | 构造一个有序序列 [out:p)，其元素位于 [b:e) 或 [b2:e2) 中但不同时位于两者中 |
| `p=set_symmetric_difference(b,e,b2,e2,out,f)` | 构造一个有序序列 [out:p)，其元素位于 [b:e) 或 [b2:e2) 中但不同时位于两者中，使用 f 进行比较 |

例如：

```
string s1 = "qwertyasdfgzxcvb";
string s2 = "poluysadf/g,mnb'";
sort(s1.begin(), s1.end());
sort(s2.begin(), s2.end()); // the set algorithms require sorted sequences

string s3(s1.size()+s2.size(), '*'); // set aside enough space for the largest possible result
cout << s3 << "\n";
auto up = set_union(s1.begin(), s1.end(), s2.begin(), s2.end(), s3.begin());
cout << s3 << "\n";
for (auto p = s3.begin(); p!=up; ++p)
    cout << *p;
cout << "\n";

s3.assign(s1.size()+s2.size(), '+');
up = set_difference(s1.begin(), s1.end(), s2.begin(), s2.end(), s3.begin());
cout << s3 << "\n";
for (auto p = s3.begin(); p!=up; ++p)
    cout << *p;
cout << "\n";
```

这个小测试产生：

```
*****************
.abcdefgimnopqrstuvxyz
ceqrtvwxz****************
ceqrtvwxz
```

## 32.6.4 堆

堆是一种紧凑的数据结构，它使值最高的元素位于最前面。可以把堆看作二叉树的表示。堆算法允许程序员将随机访问序列当作堆来处理。

| 操作 | 描述 |
| :--- | :--- |
| make_heap(b,e) | 使 [b,e) 准备好用作堆 |
| make_heap(b,e,f) | 使 [b,e) 准备好用作堆，使用 f 进行比较 |
| push_heap(b,e) | 将 [e-1) 添加到堆 [b,e-1) 中；之后 [b,e) 是一个堆 |
| push_heap(b,e,f) | 将元素添加到堆 [b,e-1) 中；使用 f 进行比较 |
| pop_heap(b,e) | 从堆 [b,e) 中移除 [e-1)；之后，[b,e-1) 是一个堆 |
| pop_heap(b,e,f) | 从堆 [b,e) 中移除元素，使用 f 进行比较 |
| sort_heap(b,e) | 对堆 [b,e) 排序 |
| sort_heap(b,e,f) | 对堆 [b,e) 排序，使用 f 进行比较 |
| is_heap(b,e) | [b,e) 是堆吗？ |
| is_heap(b,e,f) | 使用 f 进行比较，[b,e) 是堆吗？ |
| p=is_heap_until(b,e) | p 是满足 [b,p) 是堆的最大 p |
| p=is_heap_until(b,e,f) | p 是满足 [b,p) 是堆的最大 p，使用 f 进行比较 |

把堆 [**b:e**) 的末尾 **e** 看作一个指针，该指针由 **pop_heap()** 递减，由 **push_heap()** 递增。最大元素通过读取 **b** 处的值（例如 **x=*b**）来提取，然后执行 **pop_heap()**。新元素通过写入 **e** 处（例如 **e=x**）来插入，然后执行 **push_heap()**。例如：

```c++
string s = "herewego";
make_heap(s.begin(),s.end());      // rqheeeew
pop_heap(s.begin(),s.end());        // rqheeeew
pop_heap(s.begin(),s.end()-1);      // qhgeeew
pop_heap(s.begin(),s.end()-2);      // qhgeeew
*(s.end()-3)='f';
push_heap(s.begin(),s.end()-2);     // fhegefrw
*(s.end()-2)='x';
push_heap(s.begin(),s.end()-1);     // fhefxeegw
*(s.end()-1)='y';
push_heap(s.begin(),s.end());       // yyxheefgw
sort_heap(s.begin(),s.end());       // eeefghxy
reverse(s.begin(),s.end());         // yxghfee
```

理解 **s** 变化的方式是：用户只读取 **s[0]**，并且只写入 **s[x]**，其中 **x** 是当前堆末尾的索引。堆通过将元素（始终是 **s[0]**）与 **s[x]** 交换来移除元素。

堆的要点是提供快速的元素添加以及对最高值元素的快速访问。堆的主要用途是实现优先队列。

## 32.6.5 **lexicographical_compare()**

字典序比较是我们用来对词典中的单词排序的规则。

|  | **字典序比较（§5.25.4）** |
|---|---|
| **lexicographical_compare(b,e,b2,e2)** | 是否 **[b:e)** < **[b2:e2)**？ |
| **lexicographical_compare(b,e,b2,e2,f)** | 使用 **f** 进行元素比较，是否 **[b:e)** < **[b2:e2)**？ |

我们可以这样实现 **lexicographical_compare(b,e,b2,e2)**：

```c++
template<class In, class In2>
bool lexicographical_compare(In first, In last, In2 first2, In2 last2)
{
  for (; first!=last && first2!=last2; ++first,++last) {
    if (*first<*first2)
      return true;     // (*first:last)<(*first2:last2)
    if (*first2<*first)
      return false;    // (*first2:last2)<(*first:last)
  }
  return first!=last && first2==last2;  // (*first:last) is shorter
}
```

也就是说，字符串按字符序列进行比较。例如：

```
string n1 ("10000");
string n2 ("999");

bool b1 = lexicographical_compare(n1.begin(),n1.end(),n2.begin(),n2.end());    // b1 = true
```

```
n1 = "Zebra";
n2 = "Aardvark";
bool b2 = lexicographical_compare(n1.begin(),n1.end(),n2.begin(),n2.end());    // b2 = false
```

## 32.7 最小值和最大值

值比较在许多场景中很有用：

|  | **<u>min</u> 和 <u>max</u> 家族（§iso.25.4.7）** |
|---|---|
| `x=min(a,b)` | `x` 是 <u>a</u> 和 <u>b</u> 中较小的那个 |
| `x=min(a,b,f)` | `x` 是 <u>a</u> 和 <u>b</u> 中较小的那个，使用 <u>f</u> 进行比较 |
| `x=min(e.elem)` | `x` 是 <u>(elem)</u> 中的最小元素 |
| `x=min(e.elem,f)` | `x` 是 <u>(elem)</u> 中的最小元素，使用 <u>f</u> 进行元素比较 |
| `x=max(a,b)` | `x` 是 <u>a</u> 和 <u>b</u> 中较大的那个 |
| `x=max(a,b,f)` | `x` 是 <u>a</u> 和 <u>b</u> 中较大的那个，使用 <u>f</u> 进行比较 |
| `x=max(e.elem)` | `x` 是 <u>(elem)</u> 中的最大元素 |
| `x=max(e.elem,f)` | `x` 是 <u>(elem)</u> 中的最大元素，使用 <u>f</u> 进行元素比较 |
| `pair(x,y)=minmax(a,b)` | `x` 是 <u>min(a,b)</u>，`y` 是 <u>max(a,b)</u> |
| `pair(x,y)=minmax(a,b,f)` | `x` 是 <u>min(a,b,f)</u>，`y` 是 <u>max(a,b,f)</u> |
| `pair(x,y)=minmax(e.elem)` | `x` 是 <u>min(e.elem)</u>，`y` 是 <u>max(e.elem)</u> |
| `pair(x,y)=minmax(e.elem,f)` | `x` 是 <u>min(e.elem,f)</u>，`y` 是 <u>max(e.elem,f)</u> |
| `p=min_element(b,e)` | `p` 指向 <u>[b:e)</u> 的最小元素或 <u>e</u> |
| `p=min_element(b,e,f)` | `p` 指向 <u>[b:e)</u> 的最小元素或 <u>e</u>，使用 <u>f</u> 进行元素比较 |
| `p=max_element(b,e)` | `p` 指向 <u>[b:e)</u> 的最大元素或 <u>e</u> |
| `p=max_element(b,e,f)` | `p` 指向 <u>[b:e)</u> 的最大元素或 <u>e</u>，使用 <u>f</u> 进行元素比较 |
| `pair(x,y)=minmax_element(b,e)` | `x` 是 <u>min_element(b,e)</u>，`y` 是 <u>max_element(b,e)</u> |
| `pair(x,y)=minmax_element(b,e,f)` | `x` 是 <u>min_element(b,e,f)</u>，`y` 是 <u>max_element(b,e,f)</u> |

如果我们比较两个左值，结果是对结果的引用；否则，返回一个右值。遗憾的是，接受值的版本接受 const 左值，因此你永远无法修改这些函数之一的返回值。例如：

```
int x = 7;
int y = 8;
```
