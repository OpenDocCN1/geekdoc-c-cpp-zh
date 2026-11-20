

## abs 函数

考虑一个带有以下源代码清单的程序：

```
#include <iostream>
#include <cstdlib>
int main() {std::cout << abs(-1.5) << '\n';}
```

C++ 实现被允许（但不要求）将 C abs 函数放置在全局命名空间中。

如果实现不这样做，上述程序将无法编译（避免了接下来讨论的更令人担忧的问题）。

但是，如果 C++ 实现确实这样做（在实践中并不罕见），上述程序将成功编译，但运行时行为出乎意料。

特别是，程序将输出值 1，而不是程序员可能期望的值 1.5。

由于 C abs 函数声明为 int abs(int)，使用此函数将引入从 double 到 int 的转换，导致意外结果。

- 上一张幻灯片中的问题可以轻松避免，方法如下。
- 首先，包含头文件 `cmath`，它为各种内置类型（包括 `double`）提供了 `std::abs` 的重载。
- 然后，调用函数 `std::abs`（而不是 `::abs`）。
- 例如，以下代码将按预期行为，输出值 1.5：

```
#include <iostream>
#include <cmath>
int main() {std::cout << std::abs(-1.5) << '\n';}
```

## 字面量的类型

- 指定字面量时，请注意使用正确类型的字面量，因为类型通常非常重要。
- 例如，以下代码将打印什么值，以及（更重要的是）为什么：

```
std::vector<double> values;
values.push_back(0.5);
values.push_back(0.5);
// Compute the sum of the elements in the vector values.
double sum = std::accumulate(values.begin(),
values.end(), 0);
std::cout << sum << '\n';
```

- 提示：sum 的打印值不是 1。
- 为了确定将打印什么值，请仔细查看 std::accumulate 的定义。
- 答案：sum 的打印值是 0。
- 考虑 *istream* 或 *ostream* 对象 *s*
- !*s* 等价于 *s*.fail()
- **bool**(*s*) 不等价于 *s*.good()
- *s*.good() 与 !*s*.fail() 不相同
- 不要将 *good* 用作 *fail* 的反义，因为这是错误的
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

- 上述代码运行时会做什么？
- 在构造函数中，x_ 在 y_ 之前初始化，导致在 y_ 初始化之前使用 y_
- 严格来说，这是未定义行为
- 在实践中，当构造函数体执行时，x_ 很可能只是一个垃圾值，断言将失败
- 要小心全局对象的初始化顺序
- 示例（带有三个源文件的程序）：

```
int main() {
}
```

```
#include <vector>
std::vector<int> v = {1, 2, 3, 4};
```

```
#include <vector>
extern std::vector<int> v;
std::vector<int> w = {v[0], v[1]};
```

- 不保证 v 会在 w 之前构造
- 如果 w 在 v 之前构造，将发生不好的事情
- 翻译单元（即源文件，大致来说）之间的初始化顺序没有保证

## 通过前置递增/递减实现后置递增/递减

- 使用前置递增/递减实现后置递增/递减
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

## 类大小与成员大小之和

- 编译器可以（并且确实会）向类/结构体添加填充
- 示例：

```
1 #include <iostream>
2
3 class Widget {
4 // ...
5 private:
6 char c;
7 int i;
8 };
9
10 int main() {
11 // two numbers printed not necessarily the same
12 std::cout << sizeof(char) + sizeof(int) << ' ' <<
13 sizeof(Widget) << '\n';
14 std::cout << alignof(int) << ' ' <<
15 alignof(Widget) << '\n';
16 }
```

- 许多处理器对数据放置对齐限制（例如，大小为 n 的数据类型必须对齐到起始地址为 n 的倍数）
- 其他因素也会增加类/结构体的大小（例如，虚函数表指针）

![](img/c86dde5803a22b036ed54d757bc4f205_917_0.png)

- `struct Thing { char c; int i; };`
- 假设 `sizeof(int)` 是 4，`alignof(int)` 是 4
- 实现向结构体添加填充，使 `int` 数据成员适当对齐（即，偏移量是 4 的倍数）

- 对于整型操作数，除法运算符产生代数商，丢弃任何小数部分（即，向零舍入）
- 如果商 a / b 可在结果类型中表示，
  (a / b) * b + a % b 等于 a
- 所以，假设 b 不为零且没有溢出，a % b 等于
  a - (a / b) * b
- 取模运算符的结果不一定非负
- 示例：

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
func(std::string(s) + std::string("", "") + std::string(p));
func(std::string(p) + std::string("", "") + std::string(s));
```

- 不必要的临时对象！
- 修复：

```
func(s + "", "" + p);
func(p + "", "" + s);
```

- 以下代码有什么问题？

```
std::vector<std::string> v;
std::string s("one");
v.push_back(std::string(s));
v.push_back(std::string(s + ", two"));
v.push_back(std::string("three"));
v.push_back(std::string());
```

- 同样，不必要的临时对象。
- 修复：

```
v.push_back(s);
v.push_back(s + ", two");
v.emplace_back("three");
v.emplace_back();
```

- 此代码有什么问题？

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
- 例如，如果 new Y 抛出异常，x_ 将泄漏。
- 修复：

```
class TwoResources {
public:
    TwoResources() : x_(make_unique<X>()),
                     y_(make_unique<Y>()) {}
private:
    unique_ptr<X> x_;
    unique_ptr<Y> y_;
};
```

- 以下代码有什么问题？

```
const std::string getMessage() {
    return "Hello";
}
```

- const 返回值将与移动语义交互不佳，因为返回的对象不能用作移动操作的源（因为移动操作的源必须是可修改的）。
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

- 由于使用了 std::move，返回语句中表达式的类型与函数返回类型不匹配（即，std::vector<int> 与 std::vector<int>&&）。
- 只有当返回语句中表达式的类型与函数返回类型匹配时，才能应用 RVO/NRVO。
- 因此，在这种情况下无法应用 RVO/NRVO。
- 如果类型本来就不匹配（例如，两个元素的 std::tuple 和 std::pair），那么使用 std::move 是合理的。

