

对于我们这些不经常处理美国股市的人来说，可以将公司的股票代码与公司名称保持在一起，例如，"AA":Alcoa Inc.，也就是说，我们可以保存三个对应值的映射。

首先我们创建 (symbol,price) 映射：

```
map<string,double> dow_price = {  // Dow Jones industrial index <symbol,price>:
    // for up-to-date quotes see
    // www.djindexes.com
    {"MMM",81.86},
    {"AA",34.69},
    {"MO",54.45},
    // ...
};
```

(symbol,weight) 映射：

```
map<string,double> dow_weight = {  // Dow (symbol,weight)
    {"MMM", 5.8549},
    {"AA",2.4808},
    {"MO",3.8940},
    // ...
};
```

(symbol,name) 映射：

```
map<string,string> dow_name = {  // Dow (symbol,name)
    {"MMM","3M Co."},
    {"AA", "Alcoa Inc."},
    {"MO", "Altria Group Inc."},
    // ...
};
```

有了这些映射，我们就可以方便地提取各种信息。例如：

```
double alcoa_price = dow_price["AA"];  // read values from a map
double boeing_price = dow_price["BA"];
if (dow_price.find("INTC") != dow_price.end())  // find an entry in a map
    cout << "Intel is in the Dow\n";
```

遍历映射很容易。我们只需记住键称为 first，值称为 second：

```
// write price for each company in the Dow index:
for (const auto& p : dow_price) {
    const string& symbol = p.first;      // the "ticker" symbol
    cout << symbol << " = "
         << p.second << "\n"
         << dow_name[symbol] << "\n";
}
```

我们甚至可以直接使用映射进行一些计算。特别是，我们可以计算指数，就像我们在 §21.5.3 中所做的那样。我们需要从各自的映射中提取股票价值和权重并将它们相乘。我们可以轻松编写一个函数来为任何两个 map<string,double> 执行此操作：

```
double weighted_value(
    const pair<string,double>& a,
    const pair<string,double>& b
) // extract values and multiply
{
    return a.second * b.second;
}
```

现在我们只需将该函数插入 inner_product() 的泛化版本中，就得到了我们指数的值：

```
double dow_index =
    inner_product(dow_price.begin(), dow_price.end(), // all companies
                  dow_weight.begin(),                 // their weights
                  0.0,                                // initial value
                  plus<double>(),                     // add as usual
                  weighted_value);                    // extract values and weights
        // and multiply
```

有人可能会问，为什么要用映射而不是向量来保存这样的数据？我们使用映射是为了使不同值之间的关联显式化。这是一个常见原因。另一个原因是，映射按其键定义的顺序保存其元素。当我们上面遍历 dow 时，我们按字母顺序输出了符号；如果我们使用向量，就不得不进行排序。使用映射的最常见原因很简单：我们只是想根据键查找值。对于大型序列，使用 find() 查找某个东西远比在排序结构（如映射）中查找要慢得多。

## 21.6.4 unordered_map

要在向量中查找一个元素，find() 需要从开头检查所有元素，直到找到具有正确值的元素或到达末尾。平均而言，成本与向量的长度（N）成正比；我们称该成本为 O(N)。

要在映射中查找一个元素，下标运算符需要检查树中从根到具有正确值的元素或到达叶子节点的所有元素。平均而言，成本与树的深度成正比。存储 N 个元素的平衡二叉树最大深度为 log2(N)；成本为 O(log2(N))。与 O(N) 相比，O(log2(N))——即与 log2(N) 成正比的成本——实际上相当不错：

| N | 15 | 128 | 1023 | 16,383 |
|---|---|---|---|---|
| log2(N) | 4 | 7 | 10 | 14 |

实际成本将取决于我们在搜索中多快找到值，以及比较和迭代的开销有多大。通常，追踪指针（如映射查找所做的）比递增指针（如 find() 在向量中所做的）要稍微昂贵一些。

对于某些类型，特别是整数和字符串，我们可以比映射的树搜索做得更好。我们不会深入细节，但其思想是：给定一个键，我们计算一个指向向量的索引。该索引称为哈希值，使用这种技术的容器通常称为哈希表。可能的键的数量远大于哈希表中的槽位数量。例如，我们通常使用哈希函数将数十亿可能的字符串映射为包含 1000 个元素的向量的索引。这可能很棘手，但可以处理得很好，并且对于实现大型映射特别有用。哈希表的主要优点是，平均而言，查找成本是（近似）常数，与表中的元素数量无关，即 O(1)。显然，这对于大型映射（例如包含 500,000 个网址的映射）可能是一个显著优势。有关哈希查找的更多信息，您可以查看 unordered_map 的文档（可在网上找到）或几乎任何关于数据结构的基本教材（查找“哈希表”和“哈希”）。

我们可以像这样在图形中说明在（未排序）向量、平衡二叉树和哈希表中的查找：

- 在未排序向量中查找：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_819_0.png)

- 在映射（平衡二叉树）中查找：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_819_1.png)

- 在 unordered_map（哈希表）中查找：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_819_2.png)

STL unordered_map 使用哈希表实现，就像 STL map 使用平衡二叉树实现，STL vector 使用数组实现一样。STL 的部分实用性在于将所有这些存储和访问数据的方式纳入一个共同框架中，以供算法使用。经验法则是：

- 除非有充分理由不使用，否则请使用 vector。

- 如果需要根据值进行查找（并且您的键类型具有合理且高效的小于运算），请使用 map。

- 如果需要在大型映射中进行大量查找且不需要有序遍历（并且您可以为键类型找到一个好的哈希函数），请使用 unordered_map。

在这里，我们不会详细描述 unordered_map。您可以像使用 map 一样使用键类型为 string 或 int 的 unordered_map，只不过在遍历元素时，元素将不按顺序排列。例如，我们可以像这样重写 §21.6.3 中道琼斯示例的一部分：

```
unordered_map<string, double> dow_price;

for (const auto& p : dow_price) {
    const string& symbol = p.first;    // the "ticker" symbol
    cout << symbol << "\t"
         << p.second << "\n";
    cout << dow_name[symbol] << "\n";
}
```

在 dow 中的查找现在可能更快。然而，这不会很显著，因为该指数中只有 30 家公司。如果我们一直在保存纽约证券交易所所有公司的价格，我们可能会注意到性能差异。然而，我们会注意到一个逻辑差异：迭代的输出现在将不再按字母顺序排列。

在 C++ 标准的语境下，无序映射是新事物，尚未完全成为“一等成员”，因为它们是在技术报告而非标准本身中定义的。不过，它们广泛可用，在不可用的地方，您通常可以找到它们的祖先，称为类似 hash_map 的东西。

### 试试这个

使用 #include<unordered_map> 编写一个小程序。如果这不起作用，说明您的 C++ 实现未随附 unordered_map。如果您的 C++ 实现不提供 unordered_map，则需要下载可用的实现之一（例如，请参见 www.boost.org）。

## 21.6.5 set

我们可以将集合视为一个我们不关心其值的映射，或者更确切地说，是一个没有值的映射。我们可以这样可视化集合节点：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_820_0.png)

