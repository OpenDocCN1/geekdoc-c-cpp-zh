

绝对值得。但等等，我作弊了吗？operator!= 呢，它们缺失了，所以我显然作弊了，我们本应需要四个函数，但这并不是什么大幅减少。此外，friend-trick 也不见了，所以显然这段代码不应该像以前那样工作。好消息是，我没有作弊，代码的工作方式与之前完全一样。在 C++20 中，我们只需要第 179 页清单 6.5 中提供的两个函数，就这样。原因在于编译器的两种新能力：operator reverse 和 rewrite，这些在第 192 页的 §6.6 中有详细说明。无需了解更多关于这两种能力的信息，你就可以开始编写简化的相等比较了。

## 6.2 在 C++20 之前编写带有排序比较的类

在之前的章节中，我们研究了相等比较，这是其中一部分。有时我们不仅需要检查相等性，还希望对事物进行排序。每当我们需要对类的唯一对象进行排序时，都涉及运算符 <、>、<=、>= 以及相等比较 == 和 !=，以在两个待排序对象之间建立顺序。

继续以编写医疗应用程序为例，考虑一个表示患者姓名的类。姓名之间可以相互比较。它们可以相等（或不相等）并按字母顺序排序。在我们的情况中，姓名存储在一个名为 String 的类中，该类是 char 数组的封装，并且应该提供排序比较。它通过存储指向包含姓名的实际字符串及其长度的指针来完成工作。我们的类称为 String 类，带有一个接受 char 数组的构造函数。长度由一个构造函数模板确定。为了满足患者姓名的要求，这个类应该支持相等比较并提供排序功能，这样对于两个 String 实例，我们可以判断哪个更大，或者它们是否相同。

正如你所见，或许自己也经历过，为了实现这一点，我们需要实现所有六个比较函数。这里的常见做法是拥有一个执行实际比较的函数，我们将其命名为 Compare。它返回 Ordering，这是一个具有三个不同值的类型：less（-1）、equal（0）或 greater（1）。这三个值也是飞船运算符的另一个名称的原因，这有时被称为三向比较。事实上，标准将三向比较一词用于飞船运算符。

回到 String 类。所有六个比较运算符 ==、!=、<、>、<=、>= 都会调用 Compare 并根据其返回值生成结果。此时，String 没有 C++20 飞船运算符，但 Compare 给出的结果以及 String 提供所有六个比较的事实，使得 String 的工作方式仿佛拥有了 C++20 和飞船运算符。这里使用 pre C++20 代码进行模拟，即多年来我们不得不这样做的方式。

```
class String {
public:
    template<size_t N>
    explicit String(const char (&src)[N])
        : mData(src)
        , mLen(N)
    {}

    // Helper functions which are there for completeness.
    const char* begin() const { return mData; }
    const char* end() const { return mData + mLen; }

    // The equality comparisons.
    friend bool operator==(const String& a, const String& b)
    {
        if(a.mLen != b.mLen) {
            return false; // Early exit for performance
        }

        return Ordering::Equal == Compare(a, b);
    }

    friend bool operator!=(const String& a, const String& b)
    {
        return !(a == b);
    }

    friend bool operator<(const String& a, const String& b)
    {
        return Ordering::LessThan == Compare(a, b);
    }

    friend bool operator>(const String& a, const String& b)
    {
        return Ordering::GreaterThan == Compare(a, b);
    }

    friend bool operator<=(const String& a, const String& b)
    {
        return Ordering::GreaterThan != Compare(a, b);
    }

    friend bool operator>=(const String& a, const String& b)
    {
        return Ordering::LessThan != Compare(a, b);
    }

private:
    const char* mData;
    const size_t mLen;

    static Ordering Compare(const String& a, const String& b);
};
```

String 具有相等比较（== 和 !=）和排序比较（>、<、<=、>=）。Compare 方法是私有的。Compare 返回 Ordering，如前所述，可以将其视为具有三个值 Equal、LessThan 和 GreaterThan 的枚举。可能最难的部分是 Compare 本身的实现。其余部分只是噪音。我们暂时忽略实现 Compare，专注于比较运算符以及为这个类（以及任何其他类）启用比较需要编写多少代码。

如果 String 还需要与 std::string 可比较怎么办？比较运算符的数量将增加 12 个！原因是我们需要提供两个运算符对：

- const String& a, const std::string& b
- const std::string& a, const String& b

这将产生大量样板代码。事实上，对于每个我们希望该类可比较的类型，运算符数量都会增加 12 个。假设我们还希望它与 C 风格字符串可比较，最终将得到 30 个运算符！它们都只是简单地重定向到 Compare 函数。好吧，std::string 版本会在对象上调用 .c_str。

飞船运算符正是为此而生，用于一致的比较。

## 6.3 在 C++20 中编写带有排序比较的类

C++ 中的飞船运算符写作 operator<=>，并有一个专用的返回类型，可以表示小于（-1）、等于（0）或大于（1），这与第 181 页清单 6.6 中 Compare 返回的 Ordering 类似。这个类型定义在头文件 <compare> 中，仅用于相等比较函数 == 和 != 时不需要，但一旦我们需要排序就需要它。我们将在第 186 页的 §6.4 中讨论不同的比较类型。通过 =default，我们可以为飞船运算符请求编译器提供的默认实现，就像我们之前看到的特殊成员函数和相等运算符一样。就 String 示例而言，这意味着扔掉所有运算符，用一个 operator<=> 替换它们，并像这样包含 compare 头文件：

```
#include <compare>

auto operator<=>(const String& other) const = default;
```

这不是很棒吗？从六个函数减少到一个，我们就完成了。

### 6.3.1 带有 =default 的成员逐个比较

事实是，我们还没有完成。请求默认的飞船运算符或相等运算符会导致编译器为我们进行成员逐个比较。我们的 String 类包含一个指针，在成员逐个比较期间，该指针不会被深度比较。只会比较两个指针地址。这是否正确取决于你的应用程序。例如，在指针背后的数据不重要、仅指针地址相关的场景中，=default 可能就足够了。像 shared_ptr 这样的内存管理类就是一个例子。比较两个 shared_ptr 时，只需知道两个指针不同，就知道我们正在查看两个独立的分配。这两个指针的数据是否相同是另一个问题。

每当需要比较指针所指向的数据时，=default 都是错误的解决方案。在这种情况下，两个指针地址可能不同，但它们背后的数据可能相同。例如，对于我们的 String 类，两个不同的指针仍然可以指向两个字符串，每个字符串都包含值“Franziska”，因此会被视为相等。

成员逐个比较按从上到下的声明顺序遍历成员变量。

这与特殊成员函数的行为完全相同。对于我们的 String 类，这意味着还有更多工作要做。

最终版本如下：

```
class String {
public:
    template<size_t N>
    explicit String(const char (&src)[N])
        : mData(src)
        , mLen(N)
    {}

    const char* begin() const { return mData; }
    const char* end() const { return mData + mLen; }

    auto operator<=>(const String& other) const
    {

