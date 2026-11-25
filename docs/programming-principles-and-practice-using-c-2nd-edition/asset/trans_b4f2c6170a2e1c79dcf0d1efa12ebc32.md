

Many algorithms follow the usual convention of returning the end of a sequence to represent "not found." We don't mention that for each algorithm.

## B.5.1 非修改序列算法

A nonmodifying algorithm just reads the elements of a sequence; it does not rearrange the sequence and does not change the value of the elements:

| 非修改序列算法 | |
| :--- | :--- |
| f=for_each(b,e,f) | 对 [b:e) 中的每个元素执行 f；返回 f。 |
| p=find(b,e,v) | p 指向 [b:e) 中 v 的第一次出现。 |
| p=find_if(b,e,f) | p 指向 [b:e) 中使得 f(*p) 为真的第一个元素。 |
| p=find_first_of(b,e,b2,e2) | p 指向 [b:e) 中使得存在 [b2:e2) 中的某个 q 满足 "*p==*q 的第一个元素。 |
| p=find_first_of(b,e,b2,e2,f) | p 指向 [b:e) 中使得存在 [b2:e2) 中的某个 q 满足 f(*p,*q) 的第一个元素。 |
| p=adjacent_find(b,e) | p 指向 [b:e) 中使得 "*p==*(p+1) 的第一个 p。 |
| p=adjacent_find(b,e,f) | p 指向 [b:e) 中使得 f(*p, *(p+1)) 的第一个 p。 |
| equal(b,e,b2) | [b:e) 和 [b2:b2+(e-b)) 中的所有元素是否都相等？ |
| equal(b,e,b2,f) | 使用 f(*p,*q) 作为测试，[b:e) 和 [b2:b2+(e-b)) 中的所有元素是否都相等？ |
| pair(p1,p2)=mismatch(b,e,b2) | {p1,p2} 指向 [b:e) 和 [b2:b2+(e-b)) 中第一对不满足 *p1==*p2 的元素。 |
| pair(p1,p2)=mismatch(b,e,b2,f) | {p1,p2} 指向 [b:e) 和 [b2:b2+(e-b)) 中第一对不满足 f(*p1,*p2) 的元素。 |
| p=search(b,e,b2,e2) | p 指向 [b:e) 中使得 *p 等于 [b2:e2) 中某个元素的第一个 p。 |
| p=search(b,e,b2,e2,f) | p 指向 [b:e) 中使得存在 [b2:e2) 中的某个元素 *q 满足 f(*p,*q) 的第一个 p。 |
| p=find_end(b,e,b2,e2) | p 指向 [b:e) 中使得 *p 等于 [b2:e2) 中某个元素的最后一个 p。 |
| p=find_end(b,e,b2,e2,f) | p 指向 [b:e) 中使得存在 [b2:e2) 中的某个元素 *q 满足 f(*p,*q) 的最后一个 p。 |

| 非修改序列算法（续） | |
| :--- | :--- |
| p=search_n(b,e,n,v) | p 指向 [b:e) 中使得 [p:p+n) 中的每个元素都具有值 v 的第一个元素。 |
| p=search_n(b,e,n,v,f) | p 指向 [b:e) 中使得 [p:p+n) 中的每个元素 *q 都满足 f(*q,v) 的第一个元素。 |
| x=count(b,e,v) | x 是 [b:e) 中 v 出现的次数。 |
| x=count_if(b,e,v,f) | x 是 [b:e) 中满足 f(*p,v) 的元素个数。 |

Note that nothing stops the operation passed to `for_each` from modifying elements; that's considered acceptable. Passing an operation that changes the elements it examines to some other algorithm (e.g., `count` or `==`) is not acceptable. An example (of proper use):

```
bool odd(int x) { return x&1; }

int n_even(const vector<int>& v) // count the number of even values in v
{
    return v.size()-count_if(v.begin(),v.end(),odd);
}
```

## B.5.2 修改序列算法

The modifying algorithms (also called _mutating sequence algorithms_) can (and often do) modify the elements of their argument sequences.

| 修改序列算法 | |
|---|---|
| p=transform(b,e,out,f) | 对 [b:e) 中的每个 *p1 应用 *p2=f(*p1)，将结果写入对应的 [out:out+(e-b)) 中的 *p2；p=out+(e-b)。 |
| p=transform(b,e,b2,out,f) | 对 [b:e) 中的每个 *p1 和 [b2:b2+(e-b)) 中对应的 *p2 应用 *p3=f(*p1,*p2)，将结果写入 [out:out+(e-b)) 中的 *p3；p=out+(e-b)。 |
| p=copy(b,e,out) | 将 [b:e) 复制到 [out:p)。 |
| p=copy_backward(b,e,out) | 将 [b:e) 复制到 [p:out)，从最后一个元素开始。 |

### 修改序列算法（续）

- `p=unique(b,e)` 将 `[b:e)` 中的元素移动，使得 `[b:p)` 中的相邻重复项被删除（`==` 定义“重复”）。
- `p=unique(b,e,f)` 将 `[b:e)` 中的元素移动，使得 `[b:p)` 中的相邻重复项被删除（`f` 定义“重复”）。
- `p=unique_copy(b,e,out)` 将 `[b:e)` 复制到 `[out:p)`；不复制相邻重复项。
- `p=unique_copy(b,e,out,f)` 将 `[b:e)` 复制到 `[out:p)`；不复制相邻重复项（`f` 定义“重复”）。
- `replace(b,e,v1,v2)` 将 `[b:e)` 中满足 `*q==v` 的元素 `*q` 替换为 `v2`。
- `replace(b,e,f,v2)` 将 `[b:e)` 中满足 `f(*q)` 的元素 `*q` 替换为 `v2`。
- `p=replace_copy(b,e,out,v,v2)` 将 `[b:e)` 复制到 `[out:p)`，将满足 `*q==v` 的元素 `*q` 替换为 `v2`。
- `p=replace_copy(b,e,out,f,v2)` 将 `[b:e)` 复制到 `[out:p)`，将满足 `f(*q)` 的元素 `*q` 替换为 `v2`。
- `p=remove(b,e,v)` 将 `[b:e)` 中的元素 `*q` 移动，使得 `[b:p)` 成为满足 `!(*q==v)` 的元素。
- `p=remove(b,e,v,f)` 将 `[b:e)` 中的元素 `*q` 移动，使得 `[b:p)` 成为满足 `!(f(*q))` 的元素。
- `p=remove_copy(b,e,out,v)` 将 `[b:e)` 中满足 `!(*q==v)` 的元素复制到 `[out:p)`。
- `p=remove_copy_if(b,e,out,f)` 将 `[b:e)` 中满足 `!(f(*q))` 的元素复制到 `[out:p)`。
- `reverse(b,e)` 反转 `[b:e)` 中元素的顺序。
- `p=reverse_copy(b,e,out)` 将 `[b:e)` 以逆序复制到 `[out:p)`。
- `rotate(b,m,e)` 旋转元素：将 `[b:e)` 视为一个圆圈，第一个元素紧跟在最后一个元素之后。将 `b` 移动到 `m`，并通常将 `(b+i)` 移动到 `*((b+(i+e-m))%(e-b))`。
- `p=rotate_copy(b,m,e,out)` 将 `[b:e)` 复制到一个旋转后的序列 `[out:p)`。
- `random_shuffle(b,e)` 使用默认均匀随机数生成器将 `[b:e)` 的元素洗牌成一种分布。
- `random_shuffle(b,e,f)` 使用 `f` 作为随机数生成器将 `[b:e)` 的元素洗牌成一种分布。

A shuffle algorithm shuffles its sequence much in the way we would shuffle a pack of cards; that is, after a shuffle, the elements are in a random order, where "random" is defined by the distribution produced by the random number generator.

Please note that these algorithms do not know if their argument sequence is a container, so they do not have the ability to add or remove elements. Thus, an algorithm such as remove cannot shorten its input sequence by deleting (erasing) elements; instead, it (re)moves the elements it keeps to the front of the sequence:

```
template<typename Iter>
void print_digits(const string& s, Iter b, Iter e)
{
    cout << s;
    while (b!=e) { cout << *b; ++b; }
    cout << "\n";
}

void f1()
{
    vector<int> v {1,1,1, 2,2, 3, 4,4,4, 3,3,3, 5,5,5,5, 1,1,1};
    print_digits("all: ", v.begin(), v.end());

    auto pp = unique(v.begin(), v.end());
    print_digits("head: ", v.begin(), pp);
    print_digits("tail: ", pp,v.end());

    pp=remove(v.begin(),pp,4);
    print_digits("head: ", v.begin(),pp);
    print_digits("tail: ",pp,v.end());
}
```

The resulting output is

all: 1112233443335555111
head: 1234351
tail: 443335555111
head: 123351
tail: 1443335555111

## B.5.3 实用算法

Technically, these utility algorithms are also modifying sequence algorithms, but we thought it a good idea to list them separately, lest they get overlooked.

| 实用算法 | |
| :--- | :--- |
| swap(x,y) | 交换 x 和 y。 |
| iter_swap(p,q) | 交换 *p 和 *q。 |
| swap_ranges(b,e,b2) | 交换 [b:e) 和 [b2:b2+(e-b)) 的元素。 |
| fill(b,e,v) | 将 v 赋值给 [b:e) 的每个元素。 |
| fill_n(b,n,v) | 将 v 赋值给 [b:b+n) 的每个元素。 |
| generate(b,e,f) | 将 f() 赋值给 [b:e) 的每个元素。 |
| generate_n(b,n,f) | 将 f() 赋值给 [b:b+n) 的每个元素。 |
| uninitialized_fill(b,e,v) | 用 v 初始化 [b:e) 中的所有元素。 |
| uninitialized_copy(b,e,out) | 用 [b:e) 中的对应元素初始化 [out:out+(e-b)) 的所有元素。 |

Note that uninitialized sequences should occur only at the lowest level of programming, usually inside the implementation of containers. Elements that are targets of uninitialized fill or uninitialized copy must be of built-in type or uninitialized.

## B.5.4 排序和搜索

Sorting and searching are fundamental and the needs of programmers are quite varied. Comparison is by default done using the < operator, and equivalence of a pair of values a and b is determined by !(a<b)&&!(b<a) rather than requiring operator ==.

| 排序和搜索 | |
| :--- | :--- |
| sort(b,e) | 排序 [b:e)。 |
| sort(b,e,f) | 使用 f(*p,*q) 作为排序标准对 [b:e) 进行排序。 |
| stable_sort(b,e) | 排序 [b:e)，保持等价元素的顺序。 |
| stable_sort(b,e,f) | 使用 f(*p,*q) 作为排序标准对 [b:e) 进行排序，保持等价元素的顺序。 |
| partial_sort(b,m,e) | 对 [b:e) 进行排序，使 [b:m) 有序；[m:e) 无需排序。 |
| partial_sort(b,m,e,f) | 使用 f(*p,*q) 作为排序标准对 [b:e) 进行排序，使 [b:m) 有序；[m:e) 无需排序。 |

