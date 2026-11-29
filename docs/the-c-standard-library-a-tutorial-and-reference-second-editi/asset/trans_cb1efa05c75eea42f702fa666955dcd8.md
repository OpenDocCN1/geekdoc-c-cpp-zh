

使用 bucket_count()，您可以查询无序容器当前拥有的桶数量。此值可用于许多成员函数，这些函数提供了一个“桶接口”，您可以使用它来检查无序容器的确切内部状态。有关更多详细信息，请参见第 7.9.4 节，第 374 页；有关使用桶接口检查无序容器内部布局的示例，请参见第 7.9.7 节，第 380 页。

## 提供您自己的哈希函数

所有哈希表都使用哈希函数，该函数将您放入容器的元素值映射到特定桶。目标是两个相等的值始终产生相同的桶索引，而对于不同的值，理想情况下应处理不同的桶条目。对于任何传递的值范围，哈希函数都应提供哈希值的良好分布。

哈希函数必须是一个函数或函数对象，它以元素类型的值作为参数并返回 std::size_t 类型的值。因此，当前的桶数量不予考虑。将返回值映射到有效桶索引范围是在容器内部完成的。因此，您的目标是提供一个函数，将不同的元素值均匀地分布在范围 [0,std::size_t) 中。

以下是提供您自己的哈希函数的示例：

```
#include <functional>

class Customer {
  ...
};

class CustomerHash
{
public:
  std::size_t operator() (const Customer& c) const {
    return ...
  }
};

std::unordered_set<Customer,CustomerHash> custset;
```

在此，CustomerHash 是一个函数对象，它为类 Customer 定义了哈希函数。

与其将函数对象传递给容器类型，不如也可以将哈希函数作为构造参数传递。但是请注意，哈希函数的模板类型必须相应设置：

```
std::size_t customer_hash_func (const Customer& c)
{
  return ...
};
```

```
std::unordered_set<Customer, std::size_t(*)(const Customer&)>
  custset(20, customer_hash_func);
```

在此，`customer_hash_func()` 作为第二个构造参数传递，其类型“指向接受 Customer 并返回 std::size_t 的函数的指针”作为第二个模板参数传递。

如果未传递特殊哈希函数，则使用默认函数 `hash<>`，它作为 `<functional>` 中的函数对象提供给“常见”类型：所有整型、所有浮点类型、指针、字符串和一些特殊类型。对于所有其他类型，您必须提供自己的哈希函数。

提供一个好的哈希函数比听起来更棘手。作为经验法则，您可以使用默认哈希函数来指定您自己的哈希函数。一种天真的方法是简单地将与哈希函数相关的所有属性的哈希值相加。例如：

```
class CustomerHash
{
    public:
    std::size_t operator() (const Customer& c) const {
        return std::hash<std::string>()(c.fname) +
               std::hash<std::string>()(c.lname) +
               std::hash<long>()(c.no);
    };
};
```

在此，返回的哈希值只是 Customer 属性 fname、lname 和 no 的哈希值之和。如果这些属性类型的预定义哈希函数对给定值工作正常，则结果是范围 [0,std::size_t) 中三个值的和。根据常见的溢出规则，生成的值也应该合理地分布。

但是请注意，专家会声称这仍然是一个糟糕的哈希函数，并且提供一个好的哈希函数可能非常棘手。此外，提供这样的哈希函数似乎不像应该的那样容易。

更好的方法如下，它使用 Boost 提供的哈希函数（参见 [Boost]）和一个更方便的接口：

```
// conv/hashval.hpp
#include <functional>

// from boost (functional/hash):
// see http://www.boost.org/doc/libs/1_35_0/doc/html/hash/combine.html
template <typename T>
inline void hash_combine (std::size_t& seed, const T& val)
{
    seed ^= std::hash<T>()(val) + 0x9e3779b9 + (seed<<6) + (seed>>2);
}

// auxiliary generic functions to create a hash value using a seed
template <typename T>
inline void hash_val (std::size_t& seed, const T& val)
{
    hash_combine(seed,val);
}

template <typename T, typename... Types>
inline void hash_val (std::size_t& seed,
                      const T& val, const Types&... args)
{
    hash_combine(seed,val);
    hash_val(seed,args...);
}

// auxiliary generic function to create a hash value out of a heterogeneous list of arguments
template <typename... Types>
inline std::size_t hash_val (const Types&... args)
{
    std::size_t seed = 0;
    hash_val (seed, args...);
    return seed;
}
```

使用可变参数模板实现的便捷函数（参见第 3.1.9 节，第 26 页）允许使用任意数量的任何类型的元素调用 hash_val() 来处理所有这些值的哈希值。例如：

```
class CustomerHash
{
public:
    std::size_t operator() (const Customer& c) const {
        return hash_val(c.fname,c.lname,c.no);
    }
};
```

在内部，会调用 hash_combine()，经验表明它是通用哈希函数的一个良好候选者（参见 [HoodZobel:HashCombine]）。

特别是当哈希函数的输入值有特定约束时，您可能希望提供自己的特定哈希函数。无论如何，要验证您自己的哈希函数的效果，您可以使用桶接口（参见第 7.9.7 节，第 380 页）。

有关如何指定您自己的哈希函数的完整示例，请参见第 7.9.7 节，第 377 页。您也可以使用 lambda 表达式来指定哈希函数（有关详细信息和示例，请参见第 7.9.7 节，第 379 页）。

## 提供您自己的等价准则

作为无序容器类型的第三/第四个模板参数，您可以传递等价准则，这是一个用于在同一桶中查找相等值的谓词。默认谓词是 equal_to<>，它使用 operator == 比较元素。因此，提供有效等价准则的最便捷方法是，如果您的类型未预定义为成员函数或全局函数，则为其提供 operator ==。例如：

```
class Customer {
...
};
bool operator == (const Customer& c1, const Customer& c2) {
...
}
```

```
std::unordered_multiset<Customer,CustomerHash> custset;
std::unordered_map<Customer,std::string,CustomerHash> custmap;
```

但是，您也可以按照以下示例提供自己的等价准则：

```
#include <functional>

class Customer {
...
};
class CustomerEqual
{
public:
    bool operator() (const Customer& c1, Customer& c2) const {
        return ...
    }
};

std::unordered_set<Customer,CustomerHash,CustomerEqual> custset;
std::unordered_multimap<Customer,std::string,
                          CustomerHash,CustomerEqual> custmap;
```

在此，为类型 Customer 定义了一个函数对象，您需要在其中实现 operator()，以便它比较两个元素（或映射的两个键）并返回一个布尔值，指示它们是否相等。

有关如何提供您自己的等价准则（和哈希函数）的完整示例，请参见第 7.9.7 节，第 377 页。同样，您也可以使用 lambda 表达式来指定等价准则（有关详细信息和示例，请参见第 7.9.7 节，第 379 页）。

每当根据当前等价准则认为值相等时，它们也应根据当前哈希函数产生相同的哈希值。因此，使用非默认等价谓词实例化的无序容器通常还需要一个非确定性哈希函数。

## 7.9.3 无序容器的其他操作

无序容器的其余操作与关联容器的操作或多略相同。

### 非修改操作

无序容器提供表 7.50 中列出的非修改操作。

| 操作 | 效果 |
|---|---|
| `c.empty()` | 返回容器是否为空（等效于 `size()==0`，但可能更快） |
| `c.size()` | 返回当前元素数量 |
| `c.max_size()` | 返回可能的最大元素数量 |
| `c1 == c2` | 返回 `c1` 是否等于 `c2` |
| `c1 != c2` | 返回 `c1` 是否不等于 `c2`（等效于 `!(c1==c2)`） |

表 7.50. 无序容器的非修改操作

再次注意，对于比较，无序容器仅提供 == 和 != 运算符。16 但是，在最坏情况下，它们可能具有二次复杂度。

### 特殊搜索操作

无序容器经过优化，可快速搜索元素。为了从中受益，容器提供了特殊搜索函数（参见表 7.51）。这些函数是同名通用算法的特殊版本。您应始终优先使用无序容器的优化版本，以实现常数复杂度，而不是通用算法的线性复杂度，前提是哈希值均匀分布。例如，在 1,000 个元素的集合中搜索平均只需 1 次比较，而关联容器需要 10 次，序列容器需要 500 次（参见第 2.2 节，第 10 页）。有关这些成员函数的详细描述，包括演示其应用的示例程序，请参见第 7.7.2 节，第 319 页。

