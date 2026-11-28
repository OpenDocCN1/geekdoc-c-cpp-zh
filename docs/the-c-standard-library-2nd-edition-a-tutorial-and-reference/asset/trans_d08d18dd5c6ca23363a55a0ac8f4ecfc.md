
如果你使用算法和 lambda 来操作映射的元素，则必须显式声明元素类型：

```cpp
std::unordered_map<std::string,int> coll;
```

```
// add 10 to the value of each element:
```

```cpp
std::for_each (coll.begin(), coll.end(),
               [](pair<const std::string,int>& elem) {
                   elem.second += 10;
               });
```

与使用以下内容相比：

```cpp
pair<const std::string,int>
```

你也可以使用

```cpp
unordered_map<std::string,int>::value_type
```

或

```cpp
decltype(coll)::value_type
```

来声明元素的类型。有关同时适用于无序映射的完整映射示例，请参见第 7.8.5 节，第 345 页。

要更改元素的键，你只有一种选择：必须用具有相同值的新元素替换旧元素。这在映射中在第 7.8.2 节，第 339 页有描述。

请注意，无序映射也可用作关联数组，因此你可以使用下标运算符来访问元素。有关详细信息，请参见第 7.9.5 节，第 374 页。

还请注意，无序容器有一个额外的迭代器接口，用于遍历无序容器的桶。有关详细信息，请参见第 7.9.7 节，第 380 页。

## 插入和删除元素

表 7.54 显示了无序容器用于插入和删除元素的操作。

与使用 STL 时通常一样，你必须确保参数有效。迭代器必须指向有效位置，且范围的开头必须有一个不在结尾之后的位置。

一般来说，擦除函数不会使其他元素的迭代器和引用失效。但是，insert() 和 emplace() 成员在发生重哈希时可能会使所有迭代器失效，而对元素的引用始终保持有效。重哈希发生的原因是，由于插入，生成的元素数量等于或超过桶数乘以最大负载因子（即，当最大负载因子给出的保证将被打破时）。insert() 和 emplace() 成员不会影响对容器元素引用的有效性。

如果在处理多个元素时，对所有元素使用单个调用而不是多个调用，插入和删除会更快。但是请注意，多元素操作的异常保证会降低（参见第 7.9.6 节，第 375 页）。

请注意，插入函数 insert() 和 emplace() 的返回类型如下：

| 操作 | 效果 |
| :--- | :--- |
| c.insert(val) | 插入 val 的副本，并返回新元素的位置，对于无序容器，还返回是否成功 |
| c.insert(pos, val) | 插入 val 的副本，并返回新元素的位置（pos 用作提示，指示插入应从哪里开始搜索） |
| c.insert(beg, end) | 插入范围 [beg,end) 中所有元素的副本（不返回任何内容） |
| c.insert(initlist) | 插入初始化列表 initlist 中所有元素的副本（不返回任何内容；自 C++11 起） |
| c.emplace(args...) | 插入一个用 args 初始化的元素的副本，并返回新元素的位置，对于无序容器，还返回是否成功（自 C++11 起） |
| c.emplace_hint(pos, args...) | 插入一个用 args 初始化的元素的副本，并返回新元素的位置（pos 用作提示，指示插入应从哪里开始搜索） |
| c.erase(val) | 删除所有等于 val 的元素，并返回删除的元素数量 |
| c.erase(pos) | 删除迭代器位置 pos 处的元素，并返回随后的位置（在 C++11 之前不返回任何内容） |
| c.erase(beg, end) | 删除范围 [beg,end) 中的所有元素，并返回随后的位置（在 C++11 之前不返回任何内容） |
| c.clear() | 删除所有元素（清空容器） |

### 表 7.54. 无序容器的插入和删除操作

- **无序集合** 提供以下接口：
  ```cpp
  pair<iterator, bool> insert(const value_type& val);
  iterator insert(iterator posHint,
                  const value_type& val);
  template <typename... Args>
  pair<iterator, bool> emplace(Args&&... args);
  template <typename... Args>
  iterator emplace_hint(const_iterator posHint,
                        Args&&... args);
  ```

- **无序多重集合** 提供以下接口：
  ```cpp
  iterator insert(const value_type& val);
  iterator insert(iterator posHint,
                  const value_type& val);
  template <typename... Args>
  iterator emplace(Args&&... args);
  template <typename... Args>
  iterator emplace_hint(const_iterator posHint,
                        Args&&... args);
  ```

返回类型的差异是因为无序多重集合和多重映射允许重复项，而无序集合和映射不允许。因此，如果无序集合已经包含具有相同值的元素，插入元素可能会失败。因此，集合的返回类型使用 pair 结构返回两个值（pair 在第 5.1.1 节，第 60 页中讨论）：

- 1. pair 结构的 second 成员返回插入是否成功。
- 2. pair 结构的 first 成员返回新插入元素的位置，或如果无序集合已经包含具有相同值的元素，则返回仍然存在的元素的位置。

在所有其他情况下，函数返回新元素的位置，或者如果无序集合已经包含具有相同值的元素，则返回仍然存在的元素的位置。有关这些接口的一些示例，请参见第 7.7.2 节，第 323 页。

对于无序映射和多重映射，要插入键/值对，你必须牢记，在内部，键被视为常量。你必须提供正确的类型，或者隐式或显式类型转换。

自 C++11 起，插入元素最方便的方式是将它们作为初始化列表传递，其中第一个条目是键，第二个条目是值：

```cpp
std::unordered_map<std::string,float> coll;
```

...

```cpp
coll.insert({"otto",22.3});
```

或者，还有另外三种将值传递给无序映射或多重映射的方式，这些方式已经为映射和多重映射引入了（有关详细信息，请参见第 7.8.2 节，第 341 页）：

- 1. 使用 value_type：
  ```cpp
  std::unordered_map<std::string,float> coll;
  ...
  coll.insert(std::unordered_map<std::string,float>::value_type
  ("otto",22.3));
  coll.insert(decltype(coll)::value_type("otto",22.3));
  ```

- 2. 使用 pair<const std::string,float>：
  ```cpp
  std::unordered_map<std::string,float> coll;
  ...
  coll.insert(std::pair<std::string,float>("otto",22.3));
  coll.insert(std::pair<const std::string,float>("otto",22.3));
  ```

- 3. 使用 make_pair()：
  ```cpp
  std::unordered_map<std::string,float> coll;
  ...
  coll.insert(std::make_pair("otto",22.3));
  ```

下面是将元素插入无序映射的简单示例，同时检查插入是否成功：

```cpp
std::unordered_map<std::string,float> coll;
...
if (coll.insert(std::make_pair("otto",22.3)).second) {
    std::cout << "OK, could insert otto/22.3" << std::endl;
}
else {
    std::cout << "Oops, could not insert otto/22.3 "
              << ("key otto already exists") << std::endl;
}
```

请再次注意，当使用 emplace() 通过传递构造新元素的值来插入新元素时，你必须传递两个参数列表：一个用于键，一个用于元素。做到这一点最方便的方式如下：

```cpp
std::unordered_map<std::string,std::complex<float>> m;
m.emplace(std::piecewise_construct, // 将元组元素作为参数传递
          std::make_tuple("hello"), // 键的元素
          std::make_tuple(3.4,7.8)); // 值的元素
```

有关对 pair 进行分段构造的详细信息，请参见第 5.1.1 节，第 63 页。

请再次注意，无序映射提供了另一种使用下标运算符插入和设置元素的方便方式（请参见第 7.9.5 节，第 374 页）。

要删除具有特定值的元素，只需调用 erase()：

```cpp
std::unordered_set<Elem> coll;
...
// 删除具有传递值的所有元素
coll.erase(value);
```

请注意，此成员函数的名称与为列表提供的 remove() 不同（有关 remove() 的讨论，请参见第 7.5.2 节，第 294 页）。它的行为不同，因为它返回删除的元素数量。当用于无序映射时，它只返回 0 或 1。

如果无序多重集合或多重映射包含重复项，并且你只想删除这些重复项中的第一个元素，则不能使用 erase()。相反，你可以按如下方式编码：

```cpp
std::unordered_multimap<Key,T> coll;
...
// 删除具有传递值的第一个元素
auto pos = coll.find(value);
if (pos != coll.end()) {
    coll.erase(pos);
}
```

你应该在这里使用成员函数 find()，因为它比 find() 算法更快（请参见第 7.3.2 节，第 277 页中的示例）。

删除元素时，要小心不要砍掉自己坐着的树枝。有关此问题的详细描述，请参见第 7.8.2 节，第 342 页。
