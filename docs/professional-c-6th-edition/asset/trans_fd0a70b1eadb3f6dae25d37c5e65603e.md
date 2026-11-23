
发生的事情。随后，它演示了几个新的 C++23 范围适配器。该示例使用本章前面介绍的 myCopy() 函数。

```
void printRange(string_view msg, auto& range) { printLn("{{}}", msg, range); }

int main()
{
    vector values { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
    printRange("Original sequence: ", values);

    // Filter out all odd values, leaving only the even values.
    auto result1 { views::filter( [](const auto& value) { return value % 2 == 0; } ) };
    printRange("Only even values: ", result1);

    // Transform all values to their double value.
    auto result2 { views::transform( [](const auto& value) { return value * 2.0; } ) };
    printRange("Values doubled: ", result2);

    // Drop the first 2 elements.
    auto result3 { result2 | views::drop(2) };
    printRange("First two dropped: ", result3);

    // Reverse the view.
    auto result4 { result3 | views::reverse };
    printRange("Sequence reversed: ", result4);

    // C++23 views::zip
    vector v1 { 1, 2 };
    vector v2 { 'a', 'b', 'c' };
    auto result5 { views::zip(v1, v2) };
    printRange("views::zip: ", result5);

    // C++23 views::adjacent
    vector v3 { 1, 2, 3, 4, 5 };
    auto result6 { views::adjacent<2>(v3) };
    printRange("views::adjacent: ", result6);

    // C++23 views::chunk
    auto result7 { v3 | views::chunk(2) };
    printRange("views::chunk: ", result7);

    // C++23 views::stride
    auto result8 { v3 | views::stride(2) };
    printRange("views::stride: ", result8);

    // C++23 views::enumerate + views::split
    string lorem { "Lorem ipsum dolor sit amet" };
    for (auto [index, word] : views::split(" " ) | views::enumerate) {
        print("{}:{} ", index, string_view { word });
    }
    printLn("");
}
```

// C++23: views::as_rvalue
vector<string> words { "Lorem", "ipsum", "dolor", "sit", "amet" };
vector<string> movedWords;
auto rvalueView { words | views::as_rvalue };
myCopy(begin(rvalueView), end(rvalueView), back_inserter(movedWords));
printRange("movedWords: ", movedWords);

// C++23: Cartesian product of vector v with itself.
vector v { 0, 1, 2 };
for (auto&& [a, b] : views::cartesian_product(v, v)) {print("({},{}) ", a, b);}

本程序的输出如下：

原始序列：1, 2, 3, 4, 5, 6, 7, 8, 9, 10
仅偶数值：2, 4, 6, 8, 10
值加倍：4, 8, 12, 16, 20
前两个值：4, 8
序列反转：20, 16, 12
views::zip：1 ('a'), 2 ('b')
views::adjacent：(1, 2), (2, 3), (3, 4), (4, 5)
views::chunk：(1, 2), (3, 4), (5)
views::stride：1, 3, 5
0: 'Lorem' 1: 'ipsum' 2: 'dolor' 3: 'sit' 4: 'amet'
movedWords：lorem, ipsum, dolor, sit, amet
(0,0) (0,1) (0,2) (1,0) (1,1) (1,2) (2,0) (2,1) (2,2)

值得重申的是，视图是惰性求值的。在这个示例中，result1 视图的构造尚未执行任何实际过滤。过滤发生在 printRange() 函数遍历 result1 的元素时。

该代码片段使用 std::ranges::views 中的范围适配器对象。您也可以使用它们的构造函数来构造范围适配器。例如，result1 视图可以按以下方式构造：

```
auto result1 { ranges::filter_view { values,
[] (const auto& value) { return value % 2 == 0; } };
```

此示例创建了多个中间视图 result1、result2、result3 和 result4，以便输出它们的元素，从而更容易跟踪每个步骤中发生的情况。如果不需要这些中间视图，可以将它们全部链接到单个管道中，如下所示：

```
vector values { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
printRange("Original sequence: ", values);
auto result { values
| views::filter([] (const auto& value) { return value % 2 == 0; })
| views::transform([] (const auto& value) { return value * 2.0; })
| views::drop(2)
| views::reverse };
printRange("Final sequence: ", result);
```

输出如下。最后一行显示，最终序列与先前的 result4 视图相同。

```
Original sequence: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10
Only even values: 2, 4, 6, 8, 10
First two dropped: 6, 8, 10
Sequence reversed: 10, 8, 6
After modifying elements through a view, vector contains:
1, 2, 3, 4, 5, 60, 7, 80, 9, 100
```

## 通过视图修改元素

某些范围是只读的。例如，views::transform 的结果是一个只读视图，因为它创建了一个带有转换元素的视图，但未转换底层范围中的实际值。如果某个范围不是只读的，则可以通过视图修改该范围的元素。让我们看一个示例。

以下示例构造一个包含十个元素的 vector。然后它创建一个覆盖偶数值的视图，删除前两个偶数值，最后反转元素。基于范围的 for 循环随后将结果视图中的元素乘以 10。最后一行输出原始 values vector 中的元素，以确认某些元素已通过视图更改。

```
vector values { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
printRange("Original sequence: ", values);

// Filter out all odd values, leaving only the even values.
auto result1 { views::filter( [](const auto& value) { return value % 2 == 0; } ) };
printRange("Only even values: ", result1);

// Drop the first 2 elements.
auto result2 { result1 | views::drop(2) };
printRange("First two dropped: ", result2);

// Reverse the view.
auto result3 { result2 | views::reverse };
printRange("Sequence reversed: ", result3);

// Modify the elements using a range-based for loop.
for (auto& value : result3) { value *= 10; }
printRange("After modifying elements through a view, vector contains:\n", values);
```

本程序的输出如下：

```
Original sequence: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10
Only even values: 2, 4, 6, 8, 10
First two dropped: 6, 8, 10
Sequence reversed: 10, 8, 6
After modifying elements through a view, vector contains:
1, 2, 3, 4, 5, 60, 7, 80, 9, 100
```

## 映射元素

转换范围的元素不一定会产生具有相同类型元素的范围。相反，您可以将元素映射到另一种类型。以下示例从整数范围开始，筛选掉所有奇数元素，仅保留前三个偶数值，并使用 std::format() 将它们转换为字符串。

```
vector values { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
printRange("Original sequence: ", values);

auto result { values
| views::filter( [](const auto& value) { return value % 2 == 0; } )
| views::take(3)
| views::transform( [](const auto& v) { return format("{}", v); } ) };
printRange("Result: ", result);
```

输出如下：
原始序列：1, 2, 3, 4, 5, 6, 7, 8, 9, 10
结果："2", "4", "6"

## 范围工厂

范围库提供了以下范围工厂，用于构造按需惰性生成元素的视图：

| 范围工厂 | 描述 |
|---|---|
| empty_view | 创建一个空视图。 |
| single_view | 创建带有单个给定元素的视图。 |
| iota_view | 创建一个无界或有界视图，包含从初始值开始的元素，其中每个后续元素的值等于前一个元素的值加一。 |
| repeat_view | 创建一个重复给定值的视图。生成的视图可以是无界（无限）的，也可以由给定数量的值界定。 |
| basic_istream_view<br>istream_view | 创建一个包含通过对底层输入流调用提取运算符 operator>> 检索到的元素的视图。 |

与前一节中的范围适配器一样，范围工厂表中的名称是 std::ranges 命名空间中存在的类名，您可以直接使用它们的构造函数来创建。或者，您可以使用 std::ranges::views 命名空间中可用的工厂函数。例如，以下两条语句等效，并创建一个包含元素 10, 11, 12, ... 的无限视图：

```
std::ranges::iota_view { 10 }
std::ranges::views::iota(10)
```

让我们看看范围工厂在实践中的应用。以下示例大致基于先前的示例，但此代码没有构造包含 10 个元素的 vector，而是使用 iota 范围工厂创建一个从 10 开始的惰性无限数字序列。然后它删除所有奇数值，将剩余元素加倍，最后仅保留前十个元素，并使用 printRange() 将其输出到控制台。

```
// Create an infinite sequence of the numbers 10, 11, 12, ...
auto values { views::iota(10) };
// Filter out all odd values, leaving only the even values.
auto result { values | views::filter([](const auto value) { return value % 2 == 0; }); };
// Transform all values to their double value.
auto result2 { result | views::transform([](const auto& value) { return value * 2.0; }); };
// Take only the first ten elements.
auto result3 { result2 | views::take(10) };
printRange("Result: ", result3);
```
