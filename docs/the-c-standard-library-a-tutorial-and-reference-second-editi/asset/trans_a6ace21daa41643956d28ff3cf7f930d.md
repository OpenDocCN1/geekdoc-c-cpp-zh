

```cpp
private:
    cmp_mode mode;
public:
    // constructor for sorting criterion
    // - default criterion uses value normal
    RuntimeCmp (cmp_mode m=normal) : mode(m) {
    }
    // comparison of elements
    // - member function for any element type
    template <typename T>
    bool operator() (const T& t1, const T& t2) const {
        return mode==normal ? t1<t2 : t2<t1;
    }
    // comparison of sorting criteria
    bool operator== (const RuntimeCmp& rc) const {
        return mode == rc.mode;
    }
};

// type of a set that uses this sorting criterion
typedef set<int,RuntimeCmp> IntSet;

int main()
{
    // create, fill, and print set with normal element order
    // - uses default sorting criterion
    IntSet coll1 = { 4, 7, 5, 1, 6, 2, 5 };
    PRINT_ELEMENTS (coll1, "coll1: ");

    // create sorting criterion with reverse element order
    RuntimeCmp reverse_order (RuntimeCmp::reverse);
    // create, fill, and print set with reverse element order
    IntSet coll2 = { 4, 7, 5, 1, 6, 2, 5 };
    PRINT_ELEMENTS (coll2, "coll2: ");

    // assign elements AND sorting criterion
    coll1 = coll2;
    coll1.insert(3);
    PRINT_ELEMENTS (coll1, "coll1: ");

    // just to make sure...
    if (coll1.value_comp() == coll2.value_comp()) {
        cout << "coll1 and coll2 have the same sorting criterion"
             << endl;
    }
    else {
        cout << "coll1 and coll2 have a different sorting criterion"
             << endl;
    }
}
```

在这个程序中，类 RuntimeCmp 提供了在运行时为任何类型指定排序标准的通用能力。其默认构造函数使用默认值 normal 按升序排序。也可以传递 RuntimeCmp::reverse 来按降序排序。

程序的输出如下：

```
coll1: 1 2 4 5 6 7
coll2: 7 6 5 4 2 1
coll1: 7 6 5 4 3 2 1
coll1 and coll2 have the same sorting criterion
```

请注意，coll1 和 coll2 具有相同的类型，而将 less<> 和 greater<> 作为排序标准传递时则不是这种情况。还要注意，赋值运算符会同时赋值元素和排序标准，否则，赋值将成为破坏排序标准的简便方式。

## 7.8 映射和多重映射

映射和多重映射是以键/值对作为元素来管理的容器。这些容器会根据用于键的某个排序标准自动对其元素进行排序。两者的区别在于，多重映射允许重复项，而映射不允许（图 7.14）。

![](img/12dcf0d57e9ed461434b4913ccb9487f_344_0.png)

图 7.14. 映射和多重映射

要使用映射或多重映射，必须包含头文件 <map>：

```
#include <map>
```

在那里，类型在 std 命名空间内定义为类模板：

```
namespace std {
template <typename Key, typename T,
          typename Compare = less<Key>,
          typename Allocator = allocator<pair<const Key,T> > >
class map;

template <typename Key, typename T,
          typename Compare = less<Key>,
          typename Allocator = allocator<pair<const Key,T> > >
class multimap;
}
```

第一个模板参数是元素键的类型，第二个模板参数是元素关联值的类型。映射或多重映射的元素可以是满足以下两个要求的任何类型 Key 和 T：

- 键和值都必须可复制或可移动。
- 键必须能与排序标准进行比较。

请注意，元素类型（value_type）是 pair <const Key, T>。

可选的第三个模板参数定义排序标准。与集合一样，此排序标准必须定义“严格弱序”（参见第 7.7 节，第 314 页）。元素根据其键进行排序，因此值不影响元素的顺序。排序标准也用于检查等价性；也就是说，如果两个键都不小于另一个，则两个元素相等。

如果未传递特殊排序标准，则使用默认标准 `less<>`。函数对象 `less<>` 通过使用运算符 `<` 比较元素来对元素进行排序（有关 `less` 的详细信息，参见第 10.2.1 节，第 487 页）。

对于多重映射，具有等价键的元素的顺序是随机但稳定的。因此，插入和删除操作会保留等价元素的相对顺序（自 C++11 起保证）。

可选的第四个模板参数定义内存模型（参见第 19 章）。默认内存模型是由 C++ 标准库提供的分配器模型。

### 7.8.1 映射和多重映射的能力

与所有标准化关联容器类一样，映射和多重映射通常实现为平衡二叉树（图 7.15）。标准未对此作出规定，但这是由映射和多重映射操作的复杂性所决定的。事实上，集合、多重集合、映射和多重映射通常使用相同的内部数据类型。因此，你可以将集合和多重集合视为特殊的映射和多重映射，其中元素的值和键是同一对象。因此，映射和多重映射具有集合和多重集合的所有能力和操作。不过，存在一些微小差异。首先，它们的元素是键/值对。此外，映射可以用作关联数组。

![](img/12dcf0d57e9ed461434b4913ccb9487f_345_0.png)

图 7.15. 映射和多重映射的内部结构

映射和多重映射会根据元素的键自动对其元素进行排序，因此在搜索具有特定键的元素时性能良好。搜索具有特定值的元素会导致性能不佳。自动排序对映射和多重映射施加了一个重要约束：你不能直接更改元素的键，因为这样做可能会破坏正确的顺序。要修改元素的键，必须删除具有旧键的元素，并插入具有新键和旧值的新元素（详情请参见第 7.8.2 节，第 339 页）。因此，从迭代器的角度来看，元素的键是常量。但是，只要值的类型不是常量，仍然可以直接修改元素的值。

### 7.8.2 映射和多重映射操作

### 创建、复制和销毁

表 7.40 列出了映射和多重映射的构造函数和析构函数。

| 操作 | 效果 |
| :--- | :--- |
| `map c` | 默认构造函数；创建不含任何元素的空映射/多重映射 |
| `map c(op)` | 创建使用 `op` 作为排序标准的空映射/多重映射 |
| `map c(c2)` | 拷贝构造函数；创建同类型的另一个映射/多重映射的副本（所有元素都被复制） |
| `map c = c2` | 拷贝构造函数；创建同类型的另一个映射/多重映射的副本（所有元素都被复制） |
| `map c(rv)` | 移动构造函数；创建同类型的新映射/多重映射，获取右值 `rv` 的内容（自 C++11 起） |
| `map c = rv` | 移动构造函数；创建同类型的新映射/多重映射，获取右值 `rv` 的内容（自 C++11 起） |
| `map c(beg,end)` | 创建由范围 `[beg,end)` 的元素初始化的映射/多重映射 |
| `map c(beg,end,op)` | 创建使用排序标准 `op` 并由范围 `[beg,end)` 的元素初始化的映射/多重映射 |
| `map c(initlist)` | 创建由初始化列表 `initlist` 的元素初始化的映射/多重映射（自 C++11 起） |
| `map c = initlist` | 创建由初始化列表 `initlist` 的元素初始化的映射/多重映射（自 C++11 起） |
| `c.~map()` | 销毁所有元素并释放内存 |

在这里，`map` 可以是以下类型之一：

| 映射 | 效果 |
| :--- | :--- |
| `map<Key, Val>` | 默认使用 `less<>`（运算符 `<`）对键进行排序的映射 |
| `map<Key, Val, Op>` | 默认使用 `Op` 对键进行排序的映射 |
| `multimap<Key, Val>` | 默认使用 `less<>`（运算符 `<`）对键进行排序的多重映射 |
| `multimap<Key, Val, Op>` | 默认使用 `Op` 对键进行排序的多重映射 |

表 7.40. 映射和多重映射的构造函数和析构函数

