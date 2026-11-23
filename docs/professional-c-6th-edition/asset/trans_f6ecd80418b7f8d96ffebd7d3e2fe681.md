

```cpp
// Add an error to be correlated.
void addError(const Error& error) { m_errors.push(error); }
// Retrieve the next error to be processed.
// [nodiscard] Error getError()
{
  // If there are no more errors, throw an exception.
  if (m_errors.empty()) {
    throw std::out_of_range { "No more errors." };
  }
  // Save the top element.
  Error top { m_errors.top() };
  // Remove the top element.
  m_errors.pop();
  // Return the saved element.
  return top;
}
private:
  std::priority_queue<Error> m_errors;
};
```

这里是一个展示如何使用 ErrorCorrelator 的简单测试。实际使用需要多个线程，以便一个线程添加错误，而另一个线程处理它们。如前面队列示例中所述，这需要显式同步，在第 27 章中讨论。

```cpp
ErrorCorrelator ec;
ec.addError(Error { 3, "Unable to read file" });
ec.addError(Error { 1, "Incorrect entry from user" });
ec.addError(Error { 10, "Unable to allocate memory!" });

while (true) {
  try {
    Error e { ec.getError() };
    cout << e << endl;
  } catch (const std::out_of_range&) {
    println("Finished processing errors");
    break;
  }
}
```

该程序的输出如下：

```
Unable to allocate memory! (priority 10)
Unable to read file (priority 3)
Incorrect entry from user (priority 1)
Finished processing errors
```

## 栈

栈几乎与队列相同，除了它提供 *先进后出*（FILO）语义，也称为 *后进先出*（LIFO），而不是 FIFO。它定义在 `<stack>` 中。模板定义如下：

```cpp
template <typename T, typename Container = deque<T>> class stack;
```

你可以使用 vector、list 或 deque 作为栈的底层容器。

## 栈操作

与队列一样，C++23 添加了一个接受迭代器对 [begin, end) 的构造函数，用于构造包含给定迭代器范围内元素的栈。同样与队列类似，栈提供 push()、emplace()、pop() 和 push_range()（C++23）。区别在于 push() 和 push_range() 将新元素添加到栈顶，“下压”所有先前插入的元素，而 pop() 移除栈顶元素，即最近插入的元素。top() 成员函数在 const 对象上调用时返回栈顶元素的常量引用，在非 const 对象上调用时返回非常量引用。

> **警告** pop() 不会返回被弹出的元素。如果你想保留副本，必须先使用 top() 检索它。

栈支持 empty()、size()、swap() 和标准比较运算符。

## 栈示例：修订后的错误关联器

你可以重写之前的 ErrorCorrelator 类，使其输出最近的错误，而不是优先级最高的错误。所需的唯一更改是将 m_errors 从 priority_queue 改为栈。此更改后，错误将按 LIFO 顺序分发，而不是按优先级顺序。成员函数定义无需更改，因为 push()、pop()、top() 和 empty() 成员函数同时存在于 priority_queue 和栈中。

## 关联容器

C++ 标准库提供了几种不同类型的关联容器：

- 有序关联容器：map、multimap、set 和 multiset。
- 无序关联容器：unordered_map、unordered_multimap、unordered_set 和 unordered_multiset。这些也称为哈希表。
- 平面关联容器适配器：flat_map、flat_multimap、flat_set 和 flat_multiset。这些将顺序容器适配为表现得像有序关联容器。

### 有序关联容器

与顺序容器不同，有序关联容器不以线性配置存储元素。相反，它们提供键到值的映射。它们通常提供相互等效的插入、删除和查找时间。

标准库提供了四种有序关联容器：map、multimap、set 和 multiset。这些容器中的每一个都将其元素存储在排序的树状数据结构中。

### pair 实用类

在深入探讨有序关联容器之前，让我们回顾一下在第 1 章中简要介绍的 pair 类模板。它定义在 <utility> 中，将两个可能类型不同的值组合在一起。这些值可通过 first 和 second 公共数据成员访问。所有比较运算符均受支持，并比较 first 和 second 两个值。以下是一些示例：

```cpp
// Two-argument constructor and default constructor
pair<string, int> myPair { "hello", 5 };
pair<string, int> myOtherPair;

// Can assign directly to first and second
myOtherPair.first = "hello";
myOtherPair.second = 6;

// Copy constructor
pair<string, int> myThirdPair { myOtherPair };

// operator<
if (myPair < myOtherPair) {
    println("myPair is less than myOtherPair");
} else {
    println("myPair is greater than or equal to myOtherPair");
}

// operator==
if (myOtherPair == myThirdPair) {
    println("myOtherPair is equal to myThirdPair");
} else {
    println("myOtherPair is not equal to myThirdPair");
}
```

输出如下：

```
myPair is less than myOtherPair
myOtherPair is equal to myThirdPair
```

借助类模板参数推断，你可以省略模板类型参数。以下是一个示例。注意标准字面量 s 的用法。

```cpp
pair myPair { "hello", 5 }; // Type is pair<string, int>.
```

在 C++17 引入 CTAD 支持之前，可以使用 std::make_pair() 实用函数模板从两个值构造一个 pair。以下是构造一个 int 和 double 的 pair 的三种方式：

```cpp
pair<int, double> pair1 { make_pair(5, 10.10) };
auto pair2 { make_pair(5, 10.10) };
pair pair3 { 5, 10.10 }; // CTAD
```

### map

map 定义在 <map> 中，存储键/值对，而不仅仅是单个值。插入、查找和删除都基于键；值只是“附带”的。map 这一术语源于容器将“键映射到值”的概念理解。

map 根据键保持元素的排序顺序，因此插入、删除和查找都需要对数时间。由于这种顺序，当你枚举元素时，它们将按照类型的 `operator<` 或用户定义的比较器所强加的顺序输出。它通常以某种形式的平衡树实现，例如红黑树。但是，树结构不会暴露给客户端。

当你需要基于“键”存储和检索元素，并希望它们按特定顺序排列时，应该使用 map。

### 构造 map

`map` 类模板接受四种类型：键类型、值类型、比较器类型和分配器类型。一如既往，本章中忽略分配器。比较器与前面描述的 `priority_queue` 的比较器类似。它允许你更改默认比较器。本章中仅使用默认的 `less` 比较器。使用默认比较器时，请确保你的键都能适当响应 `operator<`。如果你有兴趣了解更多细节，第 19 章解释了如何编写自己的比较器。

如果忽略比较器和分配器参数，构造 `map` 就像构造 `vector` 或 `list` 一样，只是在模板实例化中分别指定键和值类型。例如，以下代码构造一个使用 `int` 作为键、以 `Data` 类对象作为值的 `map`：

```cpp
class Data final
{
public:
    explicit Data(int value = 0) : m_value { value } { }
    int getValue() const { return m_value; }
    void setValue(int value) { m_value = value; }

private:
    int m_value;
};
...
map<int, Data> dataMap;
```

内部，`dataMap` 为映射中的每个元素存储一个 `pair<int, Data>`。

`map` 还支持统一初始化。以下映射在内部存储 `pair<string, int>` 的实例：

```cpp
map<string, int> m {
    { "Marc G.", 12 }, { "Warren B.", 34 }, { "Peter V.W.", 56 }
};
```

类模板参数推断不像通常那样工作。例如，以下代码无法编译：

```cpp
map m {
    { "Marc G.", 12 }, { "Warren B.", 34 }, { "Peter V.W.", 56 }
};
```

这行不通是因为编译器无法从例如 { "Marc G.", 12 } 推断出 `pair<string, int>`。如果你真的想这样做，可以编写以下代码（注意字符串字面量的 `s` 后缀）：

