

- 数组在内部不能仅仅交换指针。因此，`swap()` 具有线性复杂度，且迭代器和引用之后指向同一容器但不同的元素。

- 对于关联容器，仅当复制或赋值比较准则可能抛出异常时，该函数才会抛出异常。对于无序容器，仅当等价谓词或哈希函数对象可能抛出异常时，该函数才会抛出异常。对于所有其他容器，该函数不抛出异常。

- 复杂度：通常为常数。对于数组，它是线性的。

- 由于其复杂度，当你不再需要被赋值的对象时，应始终优先使用 `swap()` 而非复制赋值（参见第 7.1.2 节，第 258 页）。

- 由 array、vector、deque、list、forward list、set、multiset、map、multimap、unordered set、unordered multiset、unordered map、unordered multimap、string 提供。

## 8.5 直接元素访问

```
reference `container`::`at` (`size_type` `idx`)
const_reference `container`::`at` (`size_type` `idx`) const
```

- 返回索引为 `idx` 的元素（第一个元素的索引为 0）。

- 传递无效索引（小于 0 或等于 `size()` 或大于 `size()`）会抛出 `out_of_range` 异常。

- 返回的引用可能因后续修改或重新分配而失效。

- 如果你确定索引有效，可以使用 operator []，它更快。

- 由 array、vector、deque、string 提供。

```
T& `map`::`at` (const `key_type&` `key`)
const T& `map`::`at` (const `key_type&` `key`) const
```

- 返回映射中与 `key` 对应的值。

- 如果不存在键等于 `key` 的元素，则抛出 `out_of_range` 异常。

- 自 C++11 起可用。

- 由 map、unordered map 提供。

```
reference `container`::`operator []` (`size_type` `idx`)
const_reference `container`::`operator []` (`size_type` `idx`) const
```

- 两者都返回索引为 `idx` 的元素（第一个元素的索引为 0）。

- 传递无效索引（小于 0 或等于 `size()` 或大于 `size()`）会导致未定义行为。因此，调用者必须确保索引有效；否则，应使用 `at()`。

- 返回的引用可能因后续修改或重新分配而失效。

- 由 array、vector、deque、string 提供。

```
T& map::operator[] (const key_type& key)
T& map::operator[] (key_type&& key)
```

- 用于关联数组的 operator []。

- 返回映射中与 key 对应的值。

- 如果不存在键等于 key 的元素，这些操作会自动使用此键（复制或移动）以及由值类型的默认构造函数初始化的值创建一个新元素。因此，你不能拥有无效索引（只有错误行为）。有关详细信息，请参见第 6.2.4 节，第 185 页，和第 7.8.3 节，第 344 页。

- 使用第二种形式后，key 的状态未定义（这种形式为键尚不存在的情况提供移动语义）。

- 第一种形式等价于：
    `(*(insert(make_pair(key,T()))).first).second`

- 第二种形式自 C++11 起可用。

- 由 map、unordered_map 提供。

```
reference container::front ()
const_reference container::front () const
```

- 两者都返回第一个元素（索引为 0 的元素）。

- 调用者必须确保容器包含元素（size()>0）；否则，行为未定义。

- 对于字符串，自 C++11 起提供。

- 由 array、vector、deque、list、forward list、string 提供。

```
reference container::back ()
const_reference container::back () const
```

- 两者都返回最后一个元素（索引为 size()-1 的元素）。

- 调用者必须确保容器包含元素（size()>0）；否则，行为未定义。

- 对于字符串，自 C++11 起提供。

- 由 array、vector、deque、list、string 提供。

```
T* container::data ()
const T* container::data () const
```

- 两者都返回一个包含所有元素的普通 C 风格数组（即指向第一个元素的指针）。

- 此函数用于将数组的元素传递给 C 风格接口。

- 对于字符串，仅提供第二种形式。

- 对于数组和向量，自 C++11 起可用。

- 由 array、vector、string 提供。

## 8.6 生成迭代器的操作

以下成员函数返回用于遍历容器元素的迭代器。*表 8.1* 根据各种容器类型列出了迭代器类别（参见 *第 9.2 节，第 433 页*）。

| 容器 | 迭代器类别 |
|---|---|
| Array | 随机访问 |
| Vector | 随机访问 |
| Deque | 随机访问 |
| List | 双向 |
| Forward list | 前向 |
| Set | 双向；元素为常量 |
| Multiset | 双向；元素为常量 |
| Map | 双向；键为常量 |
| Multimap | 双向；键为常量 |
| Unordered set | 前向；元素为常量 |
| Unordered multiset | 前向；元素为常量 |
| Unordered map | 前向；键为常量 |
| Unordered multimap | 前向；键为常量 |
| String | 随机访问 |

*表 8.1. 容器类型所需的迭代器类别*

```
iterator container::begin ()
const_iterator container::begin () const
const_iterator container::cbegin () const
```

- 返回容器开头的迭代器（第一个元素的位置）。

- 如果容器为 *空*，则这些调用分别等价于 container::end() 或 container::cend()。

- 请注意，无序容器还为数值参数提供 begin() 和 cbegin() 以提供桶接口（*有关详细信息，请参见* 第 8.9.3 节，第 429 页，*）。

- cbegin() 自 C++11 起可用。

- 由 *array*、*vector*、*deque*、*list*、*forward list*、*set*、*multiset*、*map*、*multimap*、*unordered set*、*unordered multiset*、*unordered map*、*unordered multimap*、*string* 提供。

```
iterator container::end ()
const_iterator container::end () const
const_iterator container::cend () const
```

- 返回容器末尾的迭代器（最后一个元素之后的位置）。

- 如果容器为空，则这些调用分别等价于 `container::begin()` 或 `container::cbegin()`。

- 请注意，无序容器还为数值参数提供 `begin()` 和 `cbegin()` 以提供桶接口（有关详细信息，请参见第 8.9.3 节，第 430 页）。

- `cend()` 自 C++11 起可用。

- 由 array、vector、deque、list、forward list、set、multiset、map、multimap、unordered set、unordered multiset、unordered map、unordered multimap、string 提供。

```
reverse_iterator container::rbegin ()
const_reverse_iterator container::rbegin () const
const_reverse_iterator container::crbegin () const
```

- 返回用于反向遍历容器元素的反向迭代器（最后一个元素的位置）。

- 如果容器为空，则这些调用分别等价于 `container::rend()` 或 `container::crend()`。

- 有关反向迭代器的详细信息，请参见第 9.4.1 节，第 448 页。

- `crbegin()` 自 C++11 起可用。

- 由 array、vector、deque、list、set、multiset、map、multimap、string 提供。

```
reverse_iterator container::rend ()
const_reverse_iterator container::rend () const
const_reverse_iterator container::crend () const
```

- 返回用于反向遍历容器元素的反向迭代器（第一个元素之前的位置）。

- 如果容器为空，则这些调用分别等价于 `container::rbegin()` 或 `container::crbegin()`。

- 有关反向迭代器的详细信息，请参见第 9.4.1 节，第 448 页。

- `crend()` 自 C++11 起可用。

- 由 array、vector、deque、list、set、multiset、map、multimap、string 提供。

## 8.7 插入和删除元素

### 8.7.1 插入单个元素

```
iterator container::insert (const T& value)
iterator container::insert (T&& value)
pair<iterator,bool> container::insert (const T& value)
pair<iterator,bool> container::insert (T&& value)
```

