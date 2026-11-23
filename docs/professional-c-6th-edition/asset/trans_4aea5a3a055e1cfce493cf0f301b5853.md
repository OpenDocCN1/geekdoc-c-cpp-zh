
一个 unordered_map。遍历元素的方式也与 map 类似，如下例所示。

```
unordered_map<int, string> m {
    {1, "Item 1"}, {2, "Item 2"}, {3, "Item 3"}, {4, "Item 4"}
};
// Using C++23 support for formatting/printing ranges.
println("{}", m);
// Using structured bindings.
for (const auto& [key, value] : m) { print("{} = {}", key, value); }
println("");
// Without structured bindings.
for (const auto& p : m) { print("{} = {}", p.first, p.second); }
```

输出如下：

```
{4: "Item 4", 3: "Item 3", 2: "Item 2", 1: "Item 1"}
4 = Item 4, 3 = Item 3, 2 = Item 2, 1 = Item 1,
4 = Item 4, 3 = Item 3, 2 = Item 2, 1 = Item 1,
```

下表总结了 map 和 unordered_map 之间的区别。实心方框（■）表示容器支持该操作，而空心方框（□）表示不支持该操作。

| 操作 | map | unordered_map |
|---|---|---|
| at() | ■ | ■ |
| begin() | ■ | ■ |
| begin(n) | □ | ■ |
| bucket() | □ | ■ |
| bucket_count() | □ | ■ |
| bucket_size() | □ | ■ |
| cbegin() | ■ | ■ |
| cbegin(n) | □ | ■ |
| cend() | ■ | ■ |
| cend(n) | □ | ■ |
| clear() | ■ | ■ |
| contains() | ■ | ■ |
| count() | ■ | ■ |
| crbegin() | ■ | □ |
| crend() | ■ | □ |
| emplace() | ■ | ■ |
| emplace_hint() | ■ | ■ |
| empty() | ■ | ■ |
| end() | ■ | ■ |
| end(n) | □ | ■ |
| equal_range() | ■ | ■ |
| erase() | ■ | ■ |
| extract() | ■ | ■ |
| find() | ■ | ■ |
| insert() | ■ | ■ |
| insert_or_assign() | ■ | ■ |
| insert_range() (C++23) | ■ | ■ |
| iterator / const_iterator | ■ | ■ |
| load_factor() | □ | ■ |
| local_iterator / const_local_iterator | □ | ■ |
| lower_bound() | ■ | □ |
| max_bucket_count() | □ | ■ |
| max_load_factor() | □ | ■ |
| max_size() | ■ | ■ |
| merge() | ■ | ■ |
| operator[] | ■ | ■ |
| rbegin() | ■ | □ |
| rehash() | □ | ■ |
| rend() | ■ | □ |
| reserve() | □ | ■ |
| reverse_iterator / const_reverse_iterator | ■ | □ |
| size() | ■ | ■ |
| `swap()` | ■ | ■ |
| `try_emplace()` | ■ | ■ |
| `upper_bound()` | ■ | □ |

与 map 类似，unordered_map 中的所有键必须唯一。前面的表格包含若干哈希特定的成员函数。例如，`load_factor()` 返回每个桶的平均元素数量，以指示冲突的数量。`bucket_count()` 成员函数返回容器中的桶数量。它还提供 `local_iterator` 和 `const_local_iterator`，允许你遍历单个桶中的元素；但是，这些迭代器不能用于跨桶遍历。`bucket(key)` 成员函数返回包含给定键的桶的索引；`begin(n)` 返回指向索引为 n 的桶中第一个元素的 `local_iterator`，而 `end(n)` 返回指向索引为 n 的桶中最后一个元素之后位置的 `local_iterator`。下一节中的示例演示了如何使用其中一些成员函数。

## unordered_map 示例：电话簿

下面的示例使用 `unordered_map` 表示电话簿。人的姓名是键，而电话号码是与该键关联的值。

```
void printMap(const auto& m) // Abbreviated function template
{
    for (auto& [key, value] : m) {
        println("Phone: {}: {}", key, value);
    }
    println("-------------");
}

int main()
{
    // Create a hash table.
    unordered_map<string, string> phoneBook {
        {"Marc G.", "123-456789"},
        {"Scott K.", "654-987321"},
    };
    printMap(phoneBook);

    // Add/remove some phone numbers.
    phoneBook.insert(make_pair("John D.", "321-987654"));
    phoneBook["Johan G."] = "963-258147";
    phoneBook["Freddy K."] = "999-256256";
    phoneBook.erase("Freddy K.");
    printMap(phoneBook);

    // Find the bucket index for a specific key.
    const size_t bucket { phoneBook.bucket("Marc G.") };
    println("Marc G. is in bucket {} containing the following {} names:",
        bucket, phoneBook.bucket_size(bucket));

    // Get begin and end iterators for the elements in this bucket.
    // 'auto' is used here. The compiler deduces the type of
    // both as unordered_map<string, string>::const_local_iterator
    auto localBegin { phoneBook.cbegin(bucket) };
    auto localEnd { phoneBook.cend(bucket) };
    for (auto iter { localBegin }; iter != localEnd; ++iter) {
        println(*iter); // Phone: 123-456789
    }
    println("******");
    // Print some statistics about the hash table
    println("There are {} buckets.", phoneBook.bucket_count());
    println("Average number of elements in a bucket is {}.",
            phoneBook.load_factor());
}
phoneBook.load_factor();
```

可能的输出如下。请注意，不同系统上的输出可能不同，因为这取决于所使用的哈希函数和 unordered_map 本身的实现。

```
Scott K. (Phone: 654-987321)
Marc G. (Phone: 123-456789)
-------
Scott K. (Phone: 654-987321)
Marc G. (Phone: 123-456789)
Johan G. (Phone: 963-258147)
John D. (Phone: 321-987654)
-------
Marc G. is in bucket 1 containing the following 2 names:
Scott K. (Phone: 654-987321)
Marc G. (Phone: 123-456789)
-------
There are 8 buckets.
Average number of elements in a bucket is 0.5
```

## unordered_multimap

unordered_multimap 是允许具有相同键的多个元素的 unordered_map。它们的接口几乎相同，有以下区别：

- unordered_multimap 不提供 operator[] 和 at()。如果存在多个元素拥有单个键，则这些操作的语义没有意义。
- 对 unordered_multimap 的插入操作总是会成功。因此，添加单个元素的 unordered_multimap::insert() 成员函数只返回一个迭代器，而不是一个 pair。
- unordered_map 支持的 insert_or_assign() 和 try_emplace() 成员函数，unordered_multimap 不支持。

> **注意** unordered_multimap 允许插入相同的键/值对。如果你想避免这种冗余，必须在插入新元素之前显式检查。

如前面讨论 multimap 时所述，无法使用 `operator[]` 在 `unordered_multimap` 中查找元素，因为未提供该操作。你可以使用 `find()`，但它返回指向具有给定键的任意一个元素的迭代器（不一定是具有该键的第一个元素）。相反，最好使用 `equal_range()` 成员函数，它返回一对迭代器：一个指向与给定键匹配的第一个元素，另一个指向与该键匹配的最后一个元素之后的位置。`equal_range()` 的用法与前面讨论的 `multimap` 相同，因此你可以参考 `multimap` 的示例来了解其工作原理。

## unordered_set/unordered_multiset

`<unordered_set>` 定义了 `unordered_set` 和 `unordered_multiset`，它们分别与 `set` 和 `multiset` 类似，区别在于它们不按键排序，而是使用哈希函数。`unordered_set` 和 `unordered_map` 之间的差异与前面本章讨论的 `set` 和 `map` 之间的差异类似，因此此处不再详细讨论。有关 `unordered_set` 和 `unordered_multiset` 操作的完整摘要，请查阅标准库参考。

## 平面集合和平面映射关联容器适配器

C++23 引入了以下新的容器适配器：

- 在 `<flat_set>` 中定义的 `std::flat_set` 和 `flat_multiset`
- 在 `<flat_map>` 中定义的 `std::flat_map` 和 `flat_multimap`

这些适配器在顺序容器之上提供关联容器接口。`flat_set` 和 `flat_map` 要求键唯一，就像 `set` 和 `map` 一样，而 `flat_multiset` 和 `flat_multimap` 支持重复键，就像 `multiset` 和 `multimap` 一样。它们都使用 `std::less` 作为默认比较器，按键存储排序后的数据。`flat_set` 和 `flat_multiset` 提供快速键检索，而 `flat_map` 和 `flat_multimap` 提供基于键的快速值检索。`flat_set` 和 `flat_multiset` 需要一个底层顺序容器来存储其键。`flat_map` 和 `flat_multimap` 需要两个底层容器，一个用于存储键，另一个用于存储值。底层容器必须支持随机访问迭代器，例如 `vector` 和 `deque`。默认情况下，使用 `vector`。

所有平面关联容器适配器都具有与其有序对应物相似的接口，区别在于平面容器适配器不是 `node-based` 数据结构，因此没有前面本章有序关联容器上下文中讨论的节点句柄概念。另一个区别是，平面变体提供随机访问迭代器，而有序对应物仅提供双向迭代器。

有了这些平面容器适配器，标准库现在为每种关联容器类型提供三种变体；例如，现在有三种 map 容器：`map`、`unordered_map` 和 `flat_map`。三者基本工作方式相似，但它们将数据存储在截然不同的数据结构中，因此在时间和空间效率上有所不同。由于平面关联容器适配器将数据按顺序容器中的排序方式存储，它们添加和删除元素的时间复杂度均为线性，这可能比从有序和无序容器中添加和删除元素更慢。查找具有对数复杂度，与有序关联容器相同。但是，对于平面变体，查找和尤其是遍历
