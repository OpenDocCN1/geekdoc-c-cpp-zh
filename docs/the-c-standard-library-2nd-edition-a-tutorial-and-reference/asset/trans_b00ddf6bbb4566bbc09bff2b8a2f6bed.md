
elem.first 产生实际元素的键，而表达式 elem.second 产生实际元素的值。

使用迭代器的相应代码（在 C++11 之前必须使用）如下所示：

```cpp
std::map<std::string,float> coll;
...
std::map<std::string,float>::iterator pos;
for (pos = coll.begin(); pos != coll.end(); ++pos) {
    std::cout << "key: "  << pos->first  << "\t"
              << "value: " << pos->second << std::endl;
}
```

这里，迭代器 pos 遍历 const string 和 float 的 pair 序列，你必须使用 operator -> 来访问实际元素的键和值。12

尝试更改键的值会导致错误：

```cpp
elem.first = "hello";    // ERROR at compile time
pos->first = "hello";    // ERROR at compile time
```

但是，更改元素的值没有问题，只要 elem 被声明为非常量引用且值的类型不是常量：

```cpp
elem.second = 13.5;     // OK
pos->second  = 13.5;    // OK
```

如果使用算法和 lambda 来操作 map 的元素，你必须显式声明元素类型：

```cpp
std::map<std::string,float> coll;
...
// add 10 to the value of each element:
std::for_each (coll.begin(), coll.end(),
    [] (std::pair<const std::string,float>& elem) {
          elem.second += 10;
      });
```

而不是使用以下内容：

```cpp
std::pair<const std::string,float>
```

你可以使用

```cpp
std::map<std::string,float>::value_type
```

或

```cpp
decltype(coll)::value_type
```

来声明元素的类型。有关完整示例，请参见第 7.8.5 节，第 345 页。

要更改元素的键，你只有一种选择：必须用具有相同值的新元素替换旧元素。下面是一个执行此操作的泛型函数：

## 7.8 映射和多重映射

339

```cpp
// cont/newkey.hpp

namespace MyLib {
  template <typename Cont>
  inline
  bool replace_key (Cont& c,
                    const typename Cont::key_type& old_key,
                    const typename Cont::key_type& new_key)
  {
    typename Cont::iterator pos;
    pos = c.find(old_key);
    if (pos != c.end()) {
      //insert new element with value of old element
      c.insert(typename Cont::value_type(new_key, pos->second));

      //remove old element
      c.erase(pos);
      return true;
    }
    else {
      //key not found
      return false;
    }
  }
}
```

insert() 和 erase() 成员函数将在下一小节中讨论。

要使用此泛型函数，只需传递容器、旧键和新键。例如：

```cpp
std::map<std::string,float> coll;
...
MyLib::replace_key(coll, "old key", "new key");
```

对于多重映射也是同样的工作方式。

请注意，映射提供了一种更方便的方式来修改元素的键。不必调用 replace_key()，你可以简单地写出以下内容：

```cpp
//insert new element with value of old element
coll["new_key"] = coll["old_key"]; //remove old element
coll.erase("old_key");
```

有关在映射中使用下标运算符的详细信息，请参见第 7.8.3 节，第 343 页。

### 插入和删除元素

| Operation | Effect |
| :--- | :--- |
| `c.insert(val)` | 插入 *val* 的副本，并返回新元素的位置；对于映射，还返回是否成功 |
| `c.insert(pos,val)` | 插入 *val* 的副本，并返回新元素的位置（*pos* 用作提示，指示插入应从何处开始搜索） |
| `c.insert(beg,end)` | 插入范围 [*beg,end*) 中所有元素的副本（不返回任何内容） |
| `c.insert(initlist)` | 插入初始化列表 *initlist* 中所有元素的副本（不返回任何内容；自 C++11 起） |
| `c.emplace(args,...)` | 插入一个用 *args* 初始化的元素的副本，并返回新元素的位置；对于映射，还返回是否成功（自 C++11 起） |
| `c.emplace_hint(pos,args,...)` | 插入一个用 *args* 初始化的元素的副本，并返回新元素的位置（*pos* 用作提示，指示插入应从何处开始搜索） |
| `c.erase(val)` | 删除所有等于 *val* 的元素，并返回删除的元素数量 |
| `c.erase(pos)` | 删除迭代器位置 *pos* 处的元素，并返回后一个位置（在 C++11 之前不返回任何内容） |
| `c.erase(beg, end)` | 删除范围 [*beg,end*) 中的所有元素，并返回后一个位置（在 C++11 之前不返回任何内容） |
| `c.clear()` | 删除所有元素（清空容器） |

表 7.45. 映射和多重映射的插入和删除操作

表 7.45 显示了映射和多重映射提供的用于插入和删除元素的操作。第 7.7.2 节（第 322 页）关于集合和多重集的说明在此也适用。特别是，这些操作的返回类型与集合和多重映射中的差异相同。但是，请注意，此处的元素是键/值对。因此，使用变得稍微复杂一些。

对于多重映射，自 C++11 起，保证 `insert()`、`emplace()` 和 `erase()` 保留等效元素的相对顺序，并且插入的元素被放置在现有等效值的末尾。

要插入键/值对，必须牢记在映射和多重映射中，键被视为常量。你必须提供正确的类型，或者需要提供隐式或显式类型转换。

自 C++11 起，插入元素最方便的方式是将它们作为初始化列表传递，其中第一个条目是键，第二个条目是值：

```cpp
std::map<std::string, float> coll;
...
coll.insert({"otto",22.3});
```

或者，还有三种其他方法可以将值传递给映射或多重映射：

- **使用 `value_type`**。为避免隐式类型转换，你可以通过使用 `value_type` 显式传递正确的类型，该类型由容器类型作为类型定义提供。例如：

```cpp
std::map<std::string,float> coll;
...
coll.insert(std::map<std::string,float>::value_type("otto", 22.3));
```

或

```cpp
coll.insert(decltype(coll)::value_type("otto",22.3));
```

- **使用 `pair<>`**。另一种方法是直接使用 `pair<>`。例如：

```cpp
std::map<std::string,float> coll;
...
//use implicit conversion:
coll.insert(std::pair<std::string,float>("otto",22.3));
//use no implicit conversion:
coll.insert(std::pair<const std::string,float>("otto",22.3));
```

在第一个 `insert()` 语句中，类型不太正确，因此会转换为实际元素类型。为此，`insert()` 成员函数定义为成员模板（参见第 3.2 节，第 34 页）。

- **使用 `make_pair()`**。在 C++11 之前，最方便的方法可能是使用 `make_pair()`，它生成一个包含作为参数传递的两个值的 `pair` 对象（参见第 5.1.1 节，第 65 页）。

```cpp
std::map<std::string,float> coll;
...
coll.insert(std::make_pair("otto",22.3));
```

同样，必要的类型转换由 `insert()` 成员模板执行。

下面是一个将元素插入映射并检查插入是否成功的简单示例：

```cpp
std::map<std::string,float> coll;
...
if (coll.insert(std::make_pair("otto",22.3)).second) {
    std::cout << "OK, could insert otto/22.3" << std::endl;
}
else {
    std::cout << "OOPS, could not insert otto/22.3 "
              << "(key otto already exists)" << std::endl;
}
```

有关 `insert()` 函数的返回值的讨论以及也适用于映射的更多示例，请参见第 7.7.2 节（第 322 页）。再次请注意，映射提供 operator[] 和 () 作为使用下标运算符插入（和设置）元素的另一种方便方式（参见第 7.8.3 节，第 343 页）。
