

- 指定字面量时，要小心使用正确类型的字面量，因为类型通常非常重要。

- 例如，以下代码会打印出什么值，以及（更重要的是）为什么：

```
std::vector<double> values;
values.push_back(0.5);
values.push_back(0.5);
// Compute the sum of the elements in the vector values.
double sum = std::accumulate(values.begin(),
                             values.end(), 0);
std::cout << sum << '\n';
```

- 提示：sum 打印出的值不是 1。

- 为了确定会打印出什么值，请仔细查看 std::accumulate 的定义。

- 答案：sum 打印出的值是 0。

## 测试流的失败状态

- 考虑 `istream` 或 `ostream` 对象 `s`
- `!s` 等价于 `s.fail()`
- `bool(s)` 不等价于 `s.good()`
- `s.good()` 不等同于 `!s.fail()`
- 不要将 `good` 用作 `fail` 的反义词，因为这是错误的

- 数据成员按声明顺序初始化

- 示例：

```
#include <cassert>

class Widget {
public:
    Widget() : y_(42), x_(y_ + 1) {assert(x_ == 43);}
    int x_;
    int y_;
};

int main() {
    Widget w;
}
```

- 以上代码运行时会发生什么？

- 在构造函数中，x_ 在 y_ 之前初始化，这导致在 y_ 初始化之前使用了 y_

- 严格来说，这是未定义行为

- 在实践中，当构造函数体执行时，x_ 很可能只是一个垃圾值，断言将会失败

- 要小心全局对象的初始化顺序

- 示例（包含三个源文件的程序）：

```
int main() {
}

#include <vector>
std::vector<int> v = {1, 2, 3, 4};

#include <vector>
extern std::vector<int> v;
std::vector<int> w = {v[0], v[1]};
```

- 不能保证 v 会在 w 之前构造

- 如果 w 在 v 之前构造，会发生糟糕的事情

- 无法保证翻译单元（即，源文件，广义上讲）之间的初始化顺序

## 通过前置递增/递减实现后置递增/递减

- 通过前置递增/递减实现后置递增/递减

- 确保前置和后置版本始终一致

- 示例：

```
class Counter {
public:
    Counter(int count = 0) : count_(count) {}
    Counter& operator++() {
        ++count_;
        return *this;
    }
    Counter operator++(int) {
        Counter old(*this);
        ++(*this);
        return old;
    }
    // similarly for prefix/postfix decrement
private:
    int count_;
};
```

- 编译器可以（并且确实会）向类/结构体添加填充

- 示例：

```
#include <iostream>

class Widget {
  // ...
private:
  char c;
  int i;
};

int main() {
  // two numbers printed not necessarily the same
  std::cout << sizeof(char) + sizeof(int) << ' ' <<
    sizeof(Widget) << '\n';
  std::cout << alignof(int) << ' ' <<
    alignof(Widget) << '\n';
}
```

- 许多处理器对数据施加对齐限制（例如，大小为 n 的数据类型必须对齐到起始地址是 n 的倍数的地址）

- 其他因素也会增加类/结构体的大小（例如，虚函数表指针）

- 考虑以下类型：

```
struct Widget {
  char c;
  int i;
};
```

- 假设 **sizeof(int)** 是 4 且 **alignof(int)** 是 4

- 编译器会向结构体添加填充，使 **int** 数据成员得到合适的对齐（即，偏移量是 4 的倍数）

- `Widget` 对象的内存布局：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1137_0.png)

对于整型操作数，除法运算符生成代数商并丢弃任何小数部分（即，向零舍入）

如果商 a / b 可以表示在结果类型中，
(a / b) * b + a % b 等于 a

因此，假设 b 不为零且没有溢出，a % b 等于
a - (a / b) * b

取模运算符的结果不一定是非负的

### 示例：

```
#include <cassert>
int main() {
    assert(5 % 3 == 2);
    assert(5 % (-3) == 2);
    assert((-5) % 3 == -2);
    assert((-5) % (-3) == -2);
}
```

- 以下代码有什么问题？

```
void func(const std::string&);
std::string s("one");
const char* p = "two";
func(std::string(s) + std::string(", ") + std::string(p));
func(std::string(p) + std::string(", ") + std::string(s));
```

- 不必要的临时对象！

- 修复：

```
func(s + ", " + p);
func(p + ", " + s);
```

## 以下代码有什么问题？

```
std::vector<std::string> v;
std::string s ("one");
v.push_back (std::string (s));
v.push_back (std::string (s + ", two"));
v.push_back (std::string ("three"));
v.push_back (std::string ());
```

- 同样，不必要的临时对象。

### 修复：

```
v.push_back (s);
v.push_back (s + ", two");
v.emplace_back ("three");
v.emplace_back ();
```

- 以下代码有什么问题？

```
class TwoResources {
public:
    TwoResources() : x_(nullptr), y_(nullptr) {
        x_ = new X;
        y_ = new Y;
    }
    ~TwoResources() {
        delete x_;
        delete y_;
    }
private:
    X* x_;
    Y* y_;
};
```

- 如果在构造函数中抛出异常，则正在构造的对象被视为未开始其生命周期，并且永远不会为该对象调用析构函数。

- 例如，如果 **new** Y 抛出异常，x_ 将会泄漏。

- 修复：

```
class TwoResources {
public:
    TwoResources() : x_(std::make_unique<X>()),
                     y_(std::make_unique<Y>()) {}
private:
    std::unique_ptr<X> x_;
    std::unique_ptr<Y> y_;
};
```

- 以下代码有什么问题？

```
const std::string getMessage() {
    return "Hello";
}
```

- const 返回值将与移动语义交互不佳，因为返回的对象不能作为移动操作的源（因为移动操作的源必须是可修改的）。

- 修复：

```
std::string getMessage() {
    return "Hello";
}
```

- 以下代码有什么问题？

```
std::vector<int> getVector() {
    std::vector<int> v;
    // calculate v
    return std::move(v);
}
```

- 由于使用了 std::move，返回语句中表达式的类型与函数返回类型不匹配（即，std::vector<int> 与 std::vector<int>&）。

- 只有当返回语句中表达式的类型与函数返回类型匹配时，才能应用 RVO/NRVO。

- 因此，在这种情况下无法应用 RVO/NRVO。

- 如果类型本来就不会匹配（例如，一个两元素的 std::tuple 和一个 std::pair），那么使用 std::move 是合理的。

- 将右值引用返回给右值引用参数可能会导致非常微妙的错误。

### 示例：

```
std::string&& join(std::string&& s, const char* p) {
    return std::move(s.append(", ").append(p));
}
```

```
std::string getMessage() { return "Hello"; }
```

```
void func() {
    const std::string& r = join(getMessage(), " World");
    // lifetime of temporary returned by getMessage
    // not extended to lifetime of r since not
    // directly bound to r
    // r now refers to destroyed temporary
}
```

### 修复：

```
std::string join(std::string&& s, const char* p) {
    return std::move(s.append(", ").append(p));
}
```

- 通过右值引用返回可能应该避免，除非在非常特殊的情况下（例如 std::forward 和 std::move）。

## 不要为 std::make_pair 提供显式模板参数

- 永远不要为 std::make_pair 提供显式模板参数。

- 设 x 和 y 分别为类型 X 和 Y 的对象。

- 以下代码有什么问题？

```
std::make_pair<X, Y>(x, y)
```

- make_pair 声明为：

```
template <class T1, class T2>
pair<V1, V2> make_pair(T1&& x, T2&& y);
```

其中 V1 和 V2（除特殊情况外）分别为 std::decay_t<T1> 和 std::decay_t<T2>

- 例如，如果 X 和 Y 为 int，则 make_pair 有两个右值引用参数，无法绑定到左值 x 和 y。

- 使用 make_pair(x, y) 或有时 pair<X, Y>(x, y)。

