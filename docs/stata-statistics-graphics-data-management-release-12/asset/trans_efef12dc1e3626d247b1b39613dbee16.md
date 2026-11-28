

## [M-5] all() — 元素比较

### 语法

```
real scalar all(real matrix L)
real scalar any(real matrix L)
real scalar allof(transmorphic matrix P, transmorphic scalar s)
real scalar anyof(transmorphic matrix P, transmorphic scalar s)
```

### 描述

all(L) 等价于 sum(!L)==0，但速度显著更快。
any(L) 等价于 sum(L)!=0，但速度稍快。
allof(P, s) 如果 P 的每个元素都等于 s 则返回 1，否则返回 0。allof(P, s) 比等价的 all(P:==s) 更快且占用内存更少。
anyof(P, s) 如果 P 的任何元素等于 s 则返回 1，否则返回 0。anyof(P, s) 比等价的 any(P:==s) 更快且占用内存更少。

### 注释

这些函数速度快，因此鼓励使用它们而非替代构造。
all() 和 any() 通常与逻辑表达式一起用于检测特殊情况，例如

```
if (any(x :< 0)) {
...
}
```

或

```
if (all(x :>= 0)) {
...
}
```

allof() 和 anyof() 用于查找特殊值：

```
if (allof(x, 0)) {
...
}
```

或

```
if (anyof(x, 0)) {
...
}
```

不要使用 allof() 和 anyof() 来检查缺失值——例如，anyof(x, .)——因为要真正检查，你不仅需要检查 .，还需要检查 .a、.b、...、.z。相反，请使用 missing(); 参见 [M-5] missing()。

### 符合性

| | |
|---|---|
| all(L), any(L): | |
| L: | r x c |
| 结果: | 1 x 1 |
| allof(P, s), anyof(P, s): | |
| P: | r x c |
| s: | 1 x 1 |
| 结果: | 1 x 1 |

### 诊断

all(L) 和 any(L) 将 L 中的缺失值视为 true。

如果 L 是 r x 0、0 x c 或 0 x 0，all(L) 和 any(L) 返回 0 (false)。

如果 P 是 r x 0、0 x c 或 0 x 0，allof(P, s) 和 anyof(P, s) 返回 0 (false)。

### 另请参见

- [M-5] utility — 矩阵实用函数

## [M-5] args() — 参数个数

### 语法

实标量 args()

### 描述

args() 返回实际传递给函数的参数个数；参见 [M-2] optargs。

### 符合性

- args():
- 结果: 1 x 1

### 诊断

无。

### 另请参见

[M-4] programming — 编程函数

### 语法

| 语法 | 描述 |
| :--- | :--- |
| `A = asarray_create([ keytype [, keydim [, minsize [, minratio [, maxratio]]]]])` | 声明 A |
| `asarray(A, key, a)` | A[key] = a |
| `a = asarray(A, key)` | a = A[key] 或 a = notfound |
| `asarray_remove(A, key)` | 如果存在，删除 A[key] |
| `bool = asarray_contains(A, key)` | A[key] 是否存在？ |
| `N = asarray_elements(A)` | A 中的元素个数 |
| `keys = asarray_keys(A)` | A 中的所有键 |
| `loc = asarray_first(A)` | 第一个元素的位置或 NULL |
| `loc = asarray_next(A, loc)` | 下一个元素的位置或 NULL |
| `key = asarray_key(A, loc)` | loc 处的键 |
| `a = asarray_contents(A, loc)` | loc 处的内容 a |
| `asarray_notfound(A, notfound)` | 设置 notfound 值 |
| `notfound = asarray_notfound(A)` | 查询 notfound 值 |

### 其中

- A: 关联数组 A[key]。由 asarray_create() 创建并传递给其他函数。如果 A 已声明，则其声明为 transmorphic 类型。
- keytype: 键的元素类型："string"、"real"、"complex" 或 "pointer"。可选；默认值为 "string"。
- keydim: 键的维度；1 <= keydim <= 50。可选；默认值为 1。

minsize: 用于加速在 A 中查找键的哈希表的初始大小；实标量；5 <= minsize <= 1,431,655,764。可选；默认值为 100。

minratio: 哈希表自动缩容时的填充比例；实标量；0 <= minratio <= 1。可选；默认值为 0.5。

maxratio: 哈希表自动扩容时的填充比例；实标量；1 < maxratio <= .（表示无穷大）。可选；默认值为 1.5。

key: 元素在 A 中存储所用的键；默认情况下为字符串标量；类型和维度通过 asarray_create() 声明。

a: A 的元素；transmorphic 类型；可以是任何大小的任何内容；不同的 A[key] 元素可以包含不同类型的内容。

bool: 布尔逻辑值；实标量；等于 1 或 0，分别表示 true 或 false。

N: 存储在 A 中的元素个数；实标量；0 <= N <= 2,147,483,647。

keys: 存在于 A 中的所有键的列表。每行是一个键。因此，如果键是字符串标量，keys 是字符串列向量；如果键是字符串向量，keys 是字符串矩阵；如果键是实标量，keys 是实列向量，以此类推。请注意 rows(keys) = N。

loc: A 中的一个位置；transmorphic 类型。第一个位置由 asarray_first() 返回，后续位置由 asarray_next() 返回。当不再有元素时，loc==NULL。

notfound: 当键不存在于 A 中时，asarray(A, key) 返回的值。默认情况下，notfound = J(0,0,.)。

### 描述

asarray() 提供一维和多维关联数组，也称为容器、映射、字典、索引和哈希表。在关联数组中，索引不再是密集整数，可以是任何内容，甚至是字符串。因此，你可能有 A["Frank Smith"] 等于某个值，而 A["Mary Jones"] 等于另一个值。在 Mata 中，你可以写 asarray(A, "Frank Smith", "something") 和 asarray(A, "Mary Jones", "somethingelse") 来定义元素，并写 asarray(A, "Frank Smith") 和 asarray(A, "Mary Jones") 来获取它们的值。

A = asarray_create() 声明（创建）一个关联数组。该函数允许参数，但它们是可选的。如果不带参数，asarray_create() 声明一个具有字符串标量键的关联数组，对应于上面的 A["Frank Smith"] 和 A["Mary Jones"] 示例。

A = asarray_create(keytype, keydim) 声明一个具有 keytype 类型键的关联数组，每个键的维度为 1 x keydim。asarray_create("string", 1) 等价于不带参数的 asarray_create()。asarray_create("string", 2) 将键声明为字符串，与之前相同，但现在它们是 1 x 2 而不是 1 x 1，因此数组元素的形式为 A["Frank Smith", "Mary Jones"]。A["Mary Jones", "Frank Smith"] 将是一个不同的元素。asarray_create("real", 2) 将键声明为实型 1 x 2，这在某种程度上对应于我们通常对矩阵的概念，即 A[i,j]。区别在于，要存储例如 A[100,980]，不需要存储数组元素，并且除了存储 A[100,980] 之外，我们还可以存储 A[3.14159,2.71828]。

asarray_create() 还有三个可选参数：minsize、minratio 和 maxratio。我们建议不要指定它们。它们在下面注释中的“设置效率参数”部分讨论。

asarray(A, k, a) 设置或重置元素 A[k] = a。请注意，如果将键声明为 1 × 2，则必须使用括号向量表示法来指定键字面量，例如 asarray(A, {100,980}, 2.15)。或者，如果 k = (100,980)，则可以在 asarray(A, k, 2.15) 中省略括号。

asarray(A, key) 返回元素 A[key]，如果元素不存在则返回 notfound。默认情况下，notfound 是 J(0,0,.)。但你可以使用 asarray_notfound() 更改它。如果你将 notfound 重新定义为 0 并将键定义为实型 1 × 2，你就可以开始高效地记录稀疏矩阵了。

asarray_remove(A, key) 删除 A[key]，如果 A[key] 已经未定义，则不执行任何操作。

asarray_contains(A, key) 如果 A[key] 已定义则返回 1，否则返回 0。

asarray_elements(A) 返回存储在 A 中的元素个数。

asarray_keys(A) 返回一个包含所有键的向量或矩阵，每行一个键。键不按字母或数字顺序排列。如果你希望它们按此顺序排列，对于标量键，请编写 sort(asarray_keys(A), 1)；一般来说，请编写 sort(asarray_keys(A), idx)；参见 [M-5] sort()。

asarray_first(A) 和 asarray_next(A, loc) 提供了一种一次获取一个键名的方法。代码：

```
for (loc=asarray_first(A); loc!=NULL; loc=asarray_next(A, loc)) {
    ...
}
```

asarray_key(A, loc) 和 asarray_contents(A, loc) 返回 loc 处的键和内容，因此循环变为

```
for (loc=asarray_first(A); loc!=NULL; loc=asarray_next(A, loc)) {
    ... asarray_key(A, loc) ...
    ... asarray_contents(A, loc) ...
}
```

asarray_notfound(A, notfound) 定义当元素不存在时 asarray(A, key) 返回的内容。默认情况下，notfound 是 J(0,0,.)，即一个 0 × 0 实矩阵。你可以随时重置 notfound。asarray_notfound(A) 返回 notfound 的当前值。

### 注释

在使用 asarray() 编写程序之前，你应该先尝试交互式使用。注释按以下标题呈现：

- 示例 1：标量键和标量内容
- 示例 2：标量键和矩阵内容
- 示例 3：向量键和标量内容；稀疏矩阵
- 设置效率参数

