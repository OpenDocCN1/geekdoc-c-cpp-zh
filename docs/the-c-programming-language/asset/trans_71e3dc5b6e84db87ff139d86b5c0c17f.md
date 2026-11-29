
```cpp
        chars.push_back(0);    // end of previous word
        chars.push_back(c);
        words.push_back(&chars.back());
    }
    else
        chars.push_back(c);
}
else
    in_word = false;
}
if (in_word)
    chars.push_back(0);        // terminate last word

if (max < chars.size()) {        // oops: chars grew beyond capacity; the words are invalid
    // ...
}
chars.shrink_to_fit();         // release any surplus capacity
```

如果我没有在这里使用 `reserve()`，那么一旦 `chars.push_back()` 导致重新分配，`words` 中的指针就会失效。所谓“失效”，我是指任何使用这些指针的行为都会是未定义行为。它们可能——也可能不——指向某个元素，但几乎可以肯定不再是重新分配之前它们所指向的那些元素。

使用 `push_back()` 及相关操作来增长 `vector` 的能力意味着，底层 C 风格地使用 `malloc()` 和 `realloc()`（§43.5）既繁琐又容易出错，因此完全没有必要。

### 31.4.1.2 vector 与嵌套

与其他数据结构相比，`vector`（以及类似地连续分配的数据结构）有三个主要优点：

-   `vector` 的元素紧凑存储：没有逐元素的内存开销。类型为 `vector<X>` 的 `vec` 所消耗的内存量大约为 `sizeof(vector<X>)+vec.size()*sizeof(X)`。`sizeof(vector<X>)` 约为 12 字节，对于较大的 vector 而言微不足道。
-   遍历 `vector` 非常快。要访问下一个元素，代码不必通过指针进行间接寻址，而现代机器针对通过类似 `vector` 的结构进行连续访问做了优化。这使得对 `vector` 元素的线性扫描（如 `find()` 和 `copy()` 中的扫描）接近最优。
-   `vector` 支持简单而高效的随机访问。正是这一点使许多针对 `vector` 的算法（如 `sort()` 和 `binary_search()`）高效。

人们很容易低估这些好处。例如，像 `list` 这样的双向链表通常每个元素会带来四个字的内存开销（两个链接加上一个自由存储区分配头），并且遍历它可能很容易比遍历包含等价数据的 `vector` 昂贵一个数量级。这种效果可能非常显著且令人惊讶，因此我建议你自己测试一下 [Stroustrup,2012a]。

紧凑性和访问效率带来的好处可能会被无意地削弱。考虑一下如何表示一个二维矩阵。有两种明显的替代方案：

-   *由 vector 组成的 vector*，即 `vector<vector<double>>`，通过 C 风格的双重下标访问：`m[i][j]`
-   一种特定的矩阵类型 `Matrix<2,double>`（第 29 章），它连续存储元素（例如在 `vector<double>` 中），并根据一对索引计算该 vector 中的位置：`m(i,j)`

一个 3×4 的 `vector<vector<double>>` 的内存布局如下所示：

![](img/5a770be110e10d07c9c365ae98349a20_919_0.png)

`Matrix<2,double>` 的内存布局如下所示：

![](img/5a770be110e10d07c9c365ae98349a20_919_1.png)

要构造 `vector<vector<double>>`，我们需要四次构造函数调用和四次自由存储区分配操作。要访问一个元素，我们需要进行双重间接寻址。

要构造 `Matrix<2,double>`，我们需要一次构造函数调用和一次自由存储区分配。要访问一个元素，我们只需要一次间接寻址。

一旦到达某一行中的一个元素，我们就不需要进一步的间接寻址来访问它的后继元素，因此访问 `vector<vector<double>>` 并不总是比访问 `Matrix<2,double>` 贵一倍。然而，对于需要高性能的算法而言，`vector<vector<double>>` 的链接结构所带来的分配、释放和访问成本可能会成为问题。

`vector<vector<double>>` 方案意味着各行可以具有不同的大小。有些情况下这是一个优点，但更常见的是，它只是制造错误的机会和测试的负担。

当我们需要更高维度时，问题和开销会变得更糟：比较一下 `vector<vector<vector<double>>>` 和 `Matrix<3,double>` 所增加的间接寻址次数和分配次数。

总之，请注意数据结构紧凑性的重要性常常被低估或削弱。这些优点既与逻辑有关，也与性能有关。再加上过度使用指针和 *new* 的倾向，我们就遇到了一个普遍的问题。例如，考虑这样一种二维结构实现：各行被实现为自由存储区上的独立对象，即 `vector<vector<double>>`；请思考其开发复杂性、运行时成本、内存成本以及出错机会。

### 31.4.1.3 `vector` 与数组

`vector` 是一种资源句柄。正是这一点使它得以调整大小，并支持高效的移动语义。然而，与那些不依赖于将元素与句柄分开存储的数据结构（例如内置数组和 `array`）相比，这偶尔会使它处于劣势。将一系列元素保存在栈上或另一个对象中可能带来性能优势；同样，也可能带来劣势。

`vector` 处理的是已正确初始化的对象。正是这一点使我们能够简单地使用它们，并依赖元素被正确销毁。然而，与那些允许未初始化元素的数据结构（例如内置数组和 `array`）相比，这偶尔会使它处于劣势。

例如，在读取到数组元素之前，我们不需要初始化它们：

```cpp
void read()
{
    array<int,MAX> a;
    for(auto& x : a)
        cin>>x;
}
```

对于 `vector`，我们可能使用 `emplace_back()` 来达到类似的效果（而不必指定 `MAX`）。

### 31.4.1.4 `vector` 与 `string`

`vector<char>` 是一个可调整大小的连续 `char` 序列，`string` 也是如此。那么，我们该如何在两者之间选择呢？

`vector` 是一种用于存储值的通用机制。它不对其中存储的值之间的关系做任何假设。对于 `vector<char>` 来说，字符串 `Hello, World!` 只是 13 个 `char` 类型元素的序列。将它们排序为 `!,HWdellloor`（前面带一个空格）是有意义的。相比之下，`string` 旨在保存字符序列。字符之间的关系被假定为重要的。因此，例如，我们很少对 `string` 中的字符排序，因为这会破坏含义。一些 `string` 操作反映了这一点（例如 `c_str()`、`>>` 和 `find()`）“知道” C 风格字符串以零结尾。`string` 的实现反映了关于我们使用字符串方式的假设。例如，短字符串优化（§19.3.3）如果不是因为我们使用许多短字符串，从而使最小化自由存储区使用变得有价值，那它纯粹是一种性能倒退。

是否应该有“短向量优化”？我怀疑没有，但要确定这一点需要进行大规模的实证研究。

### 31.4.2 列表

STL 提供了两种链表类型：

-   `list`：双向链表
-   `forward_list`：单向链表

`list` 是一种针对元素插入和删除进行了优化的序列。当你向 `list` 中插入元素或从 `list` 中删除元素时，`list` 中其他元素的位置不会受到影响。特别地，指向其他元素的迭代器也不会受到影响。

与 `vector` 相比，下标访问可能慢得令人痛苦，因此列表不提供下标访问。如有必要，请使用 `advance()` 及类似操作来遍历列表（§33.1.4）。可以使用迭代器遍历 `list`：`list` 提供双向迭代器（§33.1.2），而 `forward_list` 提供前向迭代器（这就是该类列表名称的由来）。

默认情况下，`list` 元素在内存中单独分配，并包含前驱和后继指针（§11.2.2）。与 `vector` 相比，`list` 每个元素使用更多内存（通常每个元素至少多四个字），并且遍历（迭代）显著更慢，因为它们涉及通过指针进行间接寻址，而不是简单的连续访问。

`forward_list` 是一种单向链表。可以把它看作一种针对空列表或非常短的列表进行了优化的数据结构，你通常从开头开始遍历它们。为了紧凑，`forward_list` 甚至不提供 `size()`；一个空的 `forward_list` 只占用一个字的内存。如果你需要知道 `forward_list` 的元素数量，直接数一下即可。如果元素多到使计数变得昂贵，也许你应该使用另一种容器。

除了下标访问、容量管理以及 `forward_list` 的 `size()` 之外，STL 列表提供了 `vector` 所提供的成员类型和操作（§31.4）。此外，`list` 和 `forward_list` 还提供了特定的列表成员函数：

| `list<>` 和 `forward_list<>` 都支持的操作（§iso.23.3.4.5，§iso.23.3.5.4） | |
|---|---|
| `lst.push_front(x)` | 在第一个元素之前将 `x` 添加到 `lst`（使用复制或移动） |
| `lst.pop_front()` | 从 `lst` 中移除第一个元素 |
| `lst.emplace_front(args)` | 在第一个元素之前将 `T{args}` 添加到 `lst` |
| `lst.remove(v)` | 移除 `lst` 中所有值为 `v` 的元素 |
| `lst.remove_if(f)` | 移除 `lst` 中所有满足 `f(x)==true` 的元素 |
| `lst.unique()` | 移除 `lst` 中相邻的重复元素 |
| `lst.unique(f)` | 使用 `f` 判断相等性，移除 `lst` 中相邻的重复元素 |
| `lst.merge(lst2)` | 使用 `<` 作为顺序合并有序列表 `lst` 和 `lst2`；`lst2` 被合并到 `lst` 中，并在过程中被清空 |
| `lst.merge(lst2,f)` | 使用 `f` 作为顺序合并有序列表 `lst` 和 `lst2`；`lst2` 被合并到 `lst` 中，并在过程中被清空 |
| `lst.sort()` | 使用 `<` 作为顺序对 `lst` 排序 |
| `lst.sort(f)` | 使用 `f` 作为顺序对 `lst` 排序 |
| `lst.reverse()` | 反转 `lst` 中元素的顺序；noexcept |

与通用的 `remove()` 和 `unique()` 算法（§32.5）不同，成员算法确实会影响列表的大小。例如：

```cpp
void use()
{
    list<int> lst {2,3,2,3,5};
    lst.remove(3);        // lst is now {2,2,5}
    lst.unique();         // lst is now {2,5}
    cout << lst.size() << '\n';  // writes 2
}
```

`merge()` 算法是稳定的；也就是说，等价元素保持其相对顺序。

