

核心观点是，如果没有这段代码，程序就无法工作。它无法编译，因为没有相等比较运算符。所以我们添加它们。你可以想象其他运算符（>, <, ...）的实现会是什么样子。微不足道。现在，如果我们再添加一个成员，再次是int，用来存储数字的有效位数，会怎样？当然，过程同样简单，只需添加额外的成员。哦对了，请不要忘记调整所有比较运算符。如果你忘了，这种情况时有发生，代码可以编译，但无法按预期工作。那这样呢：

```
class BCD {
public:
    BCD(int v, int significance)
        : mSignificance(significance)
        , mValue(Adjust(v))
    {}

    operator int() const { return mValue; }

    // Provide at least equality comparison
    auto operator<=>(const BCD&) const = default;

private:
    int mSignificance;  // The additional member just works
    int mValue;

    static int Adjust(int v);
};
```

我们添加了新成员并默认了飞船运算符，完成。我们摆脱了那些荒谬的样板代码。然而，还有更多。我们的代码现在更安全，并且默认正确。添加额外成员根本不需要修改比较运算符。

此外，考虑在旧世界中将类设为constexpr。将constexpr复制粘贴到所有比较运算符。使用飞船运算符时，你只需这样做：

```
constexpr auto
operator<=>(const BCD&) const = default;  // Add constexpr
```

剩下要做的就是只添加一次constexpr，运算符就搞定了。

## 6.8 应用自定义排序顺序

我们已经看到，可以自己实现飞船运算符，也可以将其默认。有时我们需要两者结合。考虑这个示例：

```
struct Address {
    std::string city;
    std::string street;
    uint32_t street_no;
    auto operator<=>(const Address&) const = default;
};
```

它模拟了一个包含城市、街道名称和门牌号的地址。当比较两个城市对象时，如果选择默认的飞船运算符实现，我们会得到城市和街道名称的字典序。然后它会将门牌号按降序排列。通常，我们处理门牌号时是按升序排列。我们可以通过为operator<=>提供自己的实现来纠正这一点：

```
struct Address {
    std::string city;
    std::string street;
    uint32_t street_no;
    auto operator<=>(const Address& rhs) const
    {
        // Sort city and street using their <=>
        if(const auto cmp = city <=> rhs.city; cmp != 0) {
            return cmp;
        } else if(const auto cmp = street <=> rhs.street;
                  cmp != 0) {
            return cmp;
        }
    }

// Next, sort street_no ascending
return rhs.street_no <=> street_no;
}

// The default should be good enough here
bool operator==(const Address&) const = default;
};
```

得益于STL容器中飞船运算符的可用性，我们可以为`std::string`调用它。通过结合C++17的if-with-init，我们可以在if语句的头部声明比较结果，并直接将其作为if条件使用。如果结果不相等，我们就有了排序顺序，并返回先前获得的值cmp。

在对两个`std::string`成员这样做之后，我们可以将街道名称按升序而不是降序排列。如3所示，这是通过交换`<=>`的参数来实现的。你还可以看到，飞船运算符也为内置类型定义。

这是一个可以默认`operator==`的情况，因为它不依赖于我们更改的排序条件。

## 6.9 飞船运算符与现有代码的交互

假设你有一个pre-C++20时代的遗留结构体。它由一些成员以及相等和小于运算符组成。这样的结构体可能如下所示：

```
struct Legacy {
  int a;

  // These define a weak order
  bool operator==(const Legacy&) const;
  bool operator<(const Legacy&) const;
};
```

这两个运算符定义了弱序。然而，由于它是在C++20之前编写的，没有飞船运算符。当然，有时这完全没问题。现在，如果我们必须编写一个新类ShinyCpp20Class，其中包含Legacy类型的字段。它应该支持排序比较，最好使用飞船运算符。问题是，我们该怎么做？编写它最高效、最省力的方式是什么？我们可以实现一个飞船运算符，对结构体的每个字段进行三向比较。这就是在编写样板代码。得益于标准的最后时刻更新，我们可以直接默认飞船运算符：

```
class ShinyCpp20Class {
    Legacy mA;
    Legacy mB;

public:
    ShinyCpp20Class(int a, int b);

    std::weak_ordering
    operator<=>(const ShinyCpp20Class&) const = default;
};
```

唯一特别的是，我们必须明确operator<=>的返回类型。不能只说auto。2表明在这种情况下，我们将weak_ordering作为返回类型。这是Legacy允许我们的。这使我们能够将pre-C++20代码纳入新代码，并在那里应用飞船运算符。

## 关于升级到C++20的一句话

当我们说一致比较时，我们是认真的。这是一件了不起的事情。一致比较使语言更强大，并减少了我们可能出错的地方。C++20确实清理了一些我们在C++20之前可能编写的糟糕代码，遗憾的是，这导致了一些有趣的情况。请看下面的代码：

```
struct A {
    bool operator==(B&) const { return true; } 1
};

struct B {
    bool operator==(const A&&) const { return false; } 2
};
```

清单6.18中的这段代码值得商榷。不是因为愚蠢的返回true和false。请看参数签名。1接受一个非const参数，这非常值得商榷。另一方面，2看起来像是应该有的签名。尽管4缺少const，只要不以B类型的const对象调用，这段代码就能正常工作。这种情况发生的概率有多大？嗯，如果存在const B对象，代码将停止编译。假设它在C++-17中编译通过，这意味着它在C++-17中工作正常，无论是否缺少const。还记得在C++-20中我们有了一致比较吗？即使没有飞船运算符，它们也是一致的。为什么？因为对于相等运算符，它允许编译器反转参数。当它对清单6.18中的代码这样做时，4在重载集中成为更好的匹配，因为它没有const。使用5需要编译器对对象A进行内部const转换。这些额外操作使3成为更好的匹配，因为不需要任何操作。现在，代码在C++-17中工作正常，但原因不对。还有像这样的更多边缘案例示例。它们都揭示了不一致性。通过将代码升级到C++-20，编译器会向你指出所有这些不一致性。假设这种情况只会非常、非常罕见地发生。

## 要点速览

- 一致比较是一项宝贵的功能，可以让我们从大量样板代码中解脱出来。同时，它确保我们的比较是异构的，从而保持一致。
- 编译器可能会反转形式为`a.operator==(b)`的每个比较：如果这是最佳匹配，编译器可以将其更改为`b.operator==(a)`。
- 因此，你不再需要friend技巧，只需将比较运算符声明为成员函数。
- 编译器还执行重写，其中`a.operator != (b)`可以重写为`!a.operator == (b)`。
- 我们可以对所有以类本身作为参数的比较运算符使用=default。
- 使用=default时，可以添加或删除constexpr。
- 请记住，=default执行成员逐个比较。这对比较运算符的含义与拷贝构造函数等特殊成员函数相同。
- 成员逐个比较按声明顺序从上到下遍历所有成员。
- 默认比较运算符时，优先使用主运算符。因为它们提供了所有比较的完整集合，并且编译器可以重写它们，这足够了。
- 当你默认operator<=>时，你会自动获得相等比较运算符。但是，如果你提供了自己的operator==实现，也请提供你自己的operator==版本。在这种情况下，请勿默认operator==，因为它仍然默认为成员逐个比较。
- 你需要包含<compare>头文件才能获得新的std类型。
- 请求比较时调用<=>，请求相等时使用==。

