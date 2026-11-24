

许多算法遵循通常的惯例，即返回序列的末尾来表示“未找到”。我们不会为每个算法都提及这一点。

### B.5.1 非修改序列算法

非修改算法只读取序列的元素；它不重新排列序列，也不更改元素的值：

| Signature | Description |
| :--- | :--- |
| `f=for_each(b,e,f)` | 对 [b:e) 中的每个元素执行 f；返回 f。 |
| `p=find(b,e,v)` | p 指向 [b:e) 中 v 的第一个出现位置。 |
| `p=find_if(b,e,f)` | p 指向 [b:e) 中第一个满足 f(*p) 的元素。 |
| `p=find_first_of(b,e,b2,e2)` | p 指向 [b:e) 中第一个元素，使得存在 [b2:e2) 中的某个 q 满足 *p==*q。 |
| `p=find_first_of(b,e,b2,e2,f)` | p 指向 [b:e) 中第一个元素，使得存在 [b2:e2) 中的某个 q 满足 f(*p,*q)。 |
| `p=adjacent_find(b,e)` | p 指向 [b:e) 中第一个 p，使得 *p==(*(p+1))。 |
| `p=adjacent_find(b,e,f)` | p 指向 [b:e) 中第一个 p，使得 f(*p, *(p+1))。 |
| `equal(b,e,b2)` | [b:e) 和 [b2:b2+(e-b)) 中的所有元素是否都相等？ |
| `equal(b,e,b2,f)` | 是否使用 f(*p,*q) 作为测试，[b:e) 和 [b2:b2+(e-b)) 中的所有元素都相等？ |
| `pair(p1,p2)=mismatch(b,e,b2)` | (p1,p2) 指向 [b:e) 和 [b2:b2+(e-b)) 中第一对不满足 *p1==*p2 的元素。 |
| `pair(p1,p2)=mismatch(b,e,b2,f)` | (p1,p2) 指向 [b:e) 和 [b2:b2+(e-b)) 中第一对不满足 f(*p1,*p2) 的元素。 |
| `p=search(b,e,b2,e2)` | p 指向 [b:e) 中第一个 *p，使得 *p 等于 [b2:e2) 中的某个元素。 |
| `p=search(b,e,b2,e2,f)` | p 指向 [b:e) 中第一个 *p，使得对于 [b2:e2) 中的某个元素 *q，f(*p,*q) 成立。 |
| `p=find_end(b,e,b2,e2)` | p 指向 [b:e) 中最后一个 *p，使得 *p 等于 [b2:e2) 中的某个元素。 |
| `p=find_end(b,e,b2,e2,f)` | p 指向 [b:e) 中最后一个 *p，使得对于 [b2:e2) 中的某个元素 *q，f(*p,*q) 成立。 |
| `p=search_n(b,e,n,v)` | p 指向 [b:e) 中第一个元素，使得 [p:p+n) 中的每个元素的值都为 v。 |
| `p=search_n(b,e,n,v,f)` | p 指向 [b:e) 中第一个元素，使得对于 [p:p+n) 中的每个元素 *q，f(*q,v) 成立。 |
| `x=count(b,e,v)` | x 是 v 在 [b:e) 中出现的次数。 |
| `x=count_if(b,e,v,f)` | x 是 [b:e) 中满足 f(*p,v) 的元素个数。 |

请注意，没有什么能阻止传递给 for_each 的操作修改元素；这被认为是可以接受的。将修改其检查元素的操作传递给其他算法（例如 count 或 ==）是不可接受的。

示例（正确用法）：

```cpp
bool odd(int x) { return x&1; }

int n_even(const vector<int>& v) // count the number of even values in v
{
    return v.size()-count_if(v.begin(),v.end(),odd);
}
```

### B.5.2 修改序列算法

修改算法（也称为变异序列算法）可以（并且经常）修改其参数序列的元素。

| Signature | Description |
| :--- | :--- |
| `p=transform(b,e,out,f)` | 将 "*p2=f(*p1) 应用于 [b:e) 中的每个 *p1，并写入到 [out:out+(e-b)) 中对应的 *p2；p=out+(e-b) |
| `p=transform(b,b,e2,out,f)` | 将 "*p3=f(*p1,*p2) 应用于 [b:e) 中的每个元素 *p1 及其对应的 [b2:b2+(e-b)) 中的元素 *p2，并写入到 [out:out+(e-b)) 中的 "*p3；p=out+(e-b) |
| `p=copy(b,e,out)` | 将 [b:e) 复制到 [out:p)。 |
| `p=copy_backward(b,e,out)` | 从最后一个元素开始，将 [b:e) 复制到 [out:p)。 |
| `p=unique(b,e)` | 移动 [b:e) 中的元素，使得 [b:p) 中移除了相邻重复项（= 定义“重复”）。 |
| `p=unique(b,e,f)` | 移动 [b:e) 中的元素，使得 [b:p) 中移除了相邻重复项（f 定义“重复”）。 |
| `p=unique_copy(b,e,out)` | 将 [b:e) 复制到 [out:p)；不复制相邻重复项。 |
| `p=unique_copy(b,e,out,f)` | 将 [b:e) 复制到 [out:p)；不复制相邻重复项（f 定义“重复”）。 |
| `replace(b,e,v,v2)` | 将 [b:e) 中 *q==v 的元素 *q 替换为 v2。 |
| `replace(b,e,f,v2)` | 将 [b:e) 中满足 f(*q) 的元素 *q 替换为 v2。 |
| `p=replace_copy(b,e,out,v,v2)` | 将 [b:e) 复制到 [out:p)，并将 [b:e) 中 *q==v 的元素 *q 替换为 v2。 |

### 修改序列算法（续）

| Signature | Description |
| :--- | :--- |
| `p=replace_copy(b,e,out,f,v2)` | 将 [b:e) 复制到 [out:p)，并将 [b:e) 中满足 f(*q) 的元素 *q 替换为 v2。 |
| `p=remove(b,e,v)` | 移动 [b:e) 中的元素 *q，使得 [b:p) 成为不满足 *q==v 的元素。 |
| `p=remove(b,e,v,f)` | 移动 [b:e) 中的元素 *q，使得 [b:p) 成为不满足 f(*q) 的元素。 |
| `p=remove_copy(b,e,out,v)` | 将 [b:e) 中不满足 *q==v 的元素复制到 [out:p)。 |
| `p=remove_copy_if(b,e,out,f)` | 将 [b:e) 中不满足 f(*q) 的元素复制到 [out:p)。 |
| `reverse(b,e)` | 反转 [b:e) 中元素的顺序。 |
| `p=reverse_copy(b,e,out)` | 以逆序将 [b:e) 复制到 [out:p)。 |
| `rotate(b,m,e)` | 旋转元素：将 [b:e) 视为一个圆圈，第一个元素紧跟在最后一个元素之后。将 *b 移动到 *m，并通常将 *(b+i) 移动到 *((b+i+(e-m))%(e-b))。 |
| `p=rotate_copy(b,m,e,out)` | 将 [b:e) 复制到一个旋转后的序列 [out:p)。 |
| `random_shuffle(b,e)` | 使用默认均匀随机数生成器，将 [b:e) 的元素洗牌成一种分布。 |
| `random_shuffle(b,e,f)` | 使用 f 作为随机数生成器，将 [b:e) 的元素洗牌成一种分布。 |

洗牌算法洗乱其序列的方式很像我们洗一副牌；也就是说，洗牌后，元素的顺序是随机的，其中“随机”由随机数生成器产生的分布定义。

请注意，这些算法不知道其参数序列是否是一个容器，因此它们没有添加或删除元素的能力。因此，诸如 remove 之类的算法无法通过删除（擦除）元素来缩短其输入序列；相反，它将保留的元素（重新）移动到序列的前面：

```cpp
typedef vector<int>::iterator VII;

void print_digits(const string& s, VII b, VII e)
{
    cout << s;
    while (b!=e) { cout << *b; ++b; }
    cout << "\n";
}
```

```cpp
void ff()
{
    int a[] = { 1, 1, 1, 2, 2, 3, 4, 4, 4, 3, 3, 3, 5, 5, 5, 5, 1, 1, 1 };
    vector<int> v(a,a+sizeof(a)/sizeof(int));
    print_digits("all: ", v.begin(), v.end());

    vector<int>::iterator pp = unique(v.begin(),v.end());
    print_digits("head: ", v.begin(),pp);
    print_digits("tail: ",pp,v.end());

    pp=remove(v.begin(),pp,4);
    print_digits("head: ",v.begin(),pp);
    print_digits("tail: ",pp,v.end());
}
```

生成的输出是

```
all: 1112234443335555111
head: 1234351
tail: 443335555111
head: 123351
tail: 1443335555111
```

### B.5.3 实用算法

从技术上讲，这些实用算法也是修改序列算法，但我们认为将它们单独列出是个好主意，以免被忽略。

| Signature | Description |
| :--- | :--- |
| `swap(x,y)` | 交换 x 和 y。 |
| `iter_swap(p,q)` | 交换 *p 和 *q。 |
| `swap_ranges(b,e,b2)` | 交换 [b:e) 和 [b2:b2+(e-b)) 的元素。 |
| `fill(b,e,v)` | 将 v 赋值给 [b:e) 中的每个元素。 |
| `fill_n(b,n,v)` | 将 v 赋值给 [b:b+n) 中的每个元素。 |
| `generate(b,e,f)` | 将 f() 赋值给 [b:e) 中的每个元素。 |
| `generate_n(b,n,f)` | 将 f() 赋值给 [b:b+n) 中的每个元素。 |
| `uninitialized_fill(b,e,v)` | 用 v 初始化 [b:e) 中的所有元素。 |
| `uninitialized_copy(b,e,out)` | 用 [b:e) 中的对应元素初始化 [out:out+(e-b)) 中的所有元素。 |

请注意，未初始化序列应仅出现在编程的最低级别，通常在容器的实现内部。uninitialized_fill 或 uninitialized_copy 的目标元素必须是内置类型或未初始化的。

### B.5.4 排序和搜索

排序和搜索是基础的，程序员的需求多种多样。比较默认使用 < 运算符进行，一对值 a 和 b 的等价性由 !(a<b)&&!(b<a) 确定，而不是要求 operator ==

| Signature | Description |
| :--- | :--- |
| `sort(b,e)` | 排序 [b:e)。 |
| `sort(b,e,f)` | 使用 f(*p,*q) 作为排序标准对 [b:e) 进行排序。 |
| `stable_sort(b,e)` | 排序 [b:e)，保持等价元素的顺序。 |
| `stable_sort(b,e,f)` | 使用 f(*p,*q) 作为排序标准对 [b:e) 进行排序，保持等价元素的顺序。 |
| `partial_sort(b,m,e)` | 对 [b:e) 进行排序以使 [b:m) 有序；[m:e) 不需要有序。 |
| `partial_sort(b,m,e,f)` | 使用 f(*p,*q) 作为排序标准对 [b:e) 进行排序以使 [b:m) 有序；[m:e) 不需要有序。 |
| `partial_sort_copy(b,b2,e2)` | 对 [b:e) 进行足够的排序，以将前 e2-b2 个元素复制到 [b2:e2)。 |
| `partial_sort_copy(b,e,b2,e2,f)` | 对 [b:e) 进行足够的排序，以将前 e2-b2 个元素复制到 [b2:e2)；使用 f 作为比较。 |
| `nth_element(b,e)` | 将 [b:e) 的第 n 个元素放到其正确位置。 |
| `nth_element(b,e,f)` | 使用 f 进行比较，将 [b:e) 的第 n 个元素放到其正确位置。 |
| `p=lower_bound(b,e,v)` | p 指向 [b:e) 中 v 的第一个出现位置。 |
| `p=lower_bound(b,e,v,f)` | p 使用 f 进行比较，指向 [b:e) 中 v 的第一个出现位置。 |
| `p=upper_bound(b,e,v)` | p 指向 [b:e) 中第一个大于 v 的值。 |
| `p=upper_bound(b,e,v,f)` | p 使用 f 进行比较，指向 [b:e) 中第一个大于 v 的值。 |
| `binary_search(b,e,v)` | v 是否在排序后的序列 [b:e) 中？ |
| `binary_search(b,e,v,f)` | v 是否在使用 f 进行比较的排序序列 [b:e) 中？ |
| `pair(p1,p2)=equal_range(b,e,v)` | [p1,p2) 是 [b:e) 中值为 v 的子序列；基本上，这是对 v 的二分查找。 |

