

```
ranges::generate(values, nextNumber);
println("Vector contains {:n}", values);
print("Four more next numbers: ");
for (unsigned i { 0 }; i < 4; ++i) { print("{} ", nextNumber()); }
```

输出如下：

Vector contains 1, 2, 3, 4, 5, 6, 7, 8, 9, 10
Four more next numbers: 1, 2, 3, 4,

如输出所示，generate() 会对 lambda 表达式进行副本。如前本章所述，可以使用 std::ref() 传递 lambda 表达式的引用，而不是创建副本：

```
ranges::generate(values, std::ref(nextNumber));
```

现在的输出为：

Vector contains 1, 2, 3, 4, 5, 6, 7, 8, 9, 10
Four more next numbers: 11, 12, 13, 14,

## 受限的 for_each

以下示例演示了如何在使用 std::ranges::views::filter（定义于 <ranges>）创建的筛选视图上使用 std::ranges::for_each() 算法。视图中仅保留向量中的偶数值。随后将此筛选视图传递给 for_each()，它将值乘以 10。输出向量的内容可确认，仅向量中的偶数值已被乘以 10。

```
vector values { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
println("Before: {:n}", values);
ranges::for_each(values | views::filter([](int value) { return value % 2 == 0; }),
                 [](int& value) { value *= 10; });
println("After: {:n}", values);
```

输出如下：

Before: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10
After: 1, 20, 3, 40, 5, 60, 7, 80, 9, 100

## 仅受限算法

C++23 引入了仅作为受限算法可用的新算法。它们均定义在 std::ranges 命名空间中。这些算法包括非修改序列算法 contains()、contains_subrange()、starts_with()、ends_with()、find_last()、find_last_if() 和 find_last_if_not()，以及折叠算法 fold_left()、fold_left_first()、fold_right()、fold_right_last()、fold_left_with_iter() 和 fold_left_first_with_iter()。

以下是部分非修改序列算法的示例：

```
vector values { 11, 22, 33, 44, 55 };
vector v { 11, 22 };
println("{} contains {} = {}", values, ranges::contains(values, 33));
println("{} contains {} = {}", values, v, ranges::contains_subrange(values, v));
println("{} starts with {} = {}", values, v, ranges::starts_with(values, v));
```

这将产生以下输出：

```
[11, 22, 33, 44, 55] contains 33 = true
[11, 22, 33, 44, 55] contains [11, 22] = true
[11, 22, 33, 44, 55] starts with [11, 22] = true
```

以下是两个折叠算法的示例。`fold_left()` 和 `fold_right()` 接受一个初始值作为其参数之一，而 `fold_left_first()` 使用给定范围中的第一个元素作为起始值，`fold_right_last()` 使用给定范围中的最后一个元素作为起始值。该示例演示了左折叠和右折叠之间的区别。`fold_left_first()` 和 `fold_right_last()` 算法返回一个 optional，因此使用 `value_or()` 来处理空结果。

```
vector values { 500.0, 10.0, 2.0 };
auto foldedLeft { ranges::fold_left_first(values, divides<>{}) };
auto foldedRight { ranges::fold_right_last(values, divides<>{}) };
println("foldedLeft = {}", foldedLeft.value_or(0.0));
println("foldedRight = {}", foldedRight.value_or(0.0));
```

输出为：

```
foldedLeft = 25
foldedRight = 100
```

左折叠运算计算 ((500.0 / 10.0) / 2.0)，而右折叠运算计算 (500.0 / (10.0 / 2.0))。

有关这些受限算法的更多详细信息，请参阅您喜欢的标准库参考资料。

## 总结

本章提供了标准库算法精选的编码示例。它还向您展示了，将这些算法与 lambda 表达式相结合，可以编写优雅且易于理解的代码。结合前面的章节，希望您能体会到标准库容器和算法的实用性和强大功能。

后续章节将继续讨论其他 C++ 标准库功能。第 21 章讨论正则表达式。第 22 章介绍日期和时间支持。第 23 章展示如何生成随机数。第 24 章介绍可供使用的多种额外词汇类型。最后，第 25 章介绍了一些更高级的功能，例如分配器以及如何编写符合标准库规范的算法和容器。

## 练习

通过解决以下练习，您可以练习本章讨论的内容。所有练习的答案均可随本书网站 www.wiley.com/go/proc++-6e 上的代码下载获得。但是，如果您在某个练习上卡住了，请先重读本章的相关部分，尝试自己找到答案，再查看网站上的解答。

练习 20-1：使用您喜欢的标准库参考资料查找 `ranges::fill()` 算法的参数。向用户询问一个数字，然后使用 `fill()` 将给定数字填充到包含 10 个整数的 `vector` 中。将 `vector` 的内容写入标准输出以进行验证。使用 `std::fill()` 算法提供第二个解决方案。

练习 20-2：回顾第 16 章中的“排列算法”部分，然后使用标准库参考资料了解它们的参数。编写一个程序，提示用户输入几个数字，然后使用其中一个排列算法打印这些数字的所有可能排列。提供两个解决方案，一个仅使用受限算法，另一个使用传统的非受限算法。

练习 20-3：编写一个名为 `trim()` 的函数，删除给定字符串开头和结尾的所有空白字符并返回结果。仅使用受限算法。提示：要检查字符 `c` 是否为空白字符，可以使用在 `<cctype>` 中定义的 `std::isspace(c)`。如果 `c` 是空白字符，它将返回非零值，否则返回 0。在 `main()` 函数中使用多个字符串测试您的实现。

练习 20-4：使用受限算法创建一个包含 1 到 20 数字的 `vector`。然后，使用单个受限算法，将所有偶数和奇数复制到 `evens` 和 `odds` 容器中，而无需对这些容器进行任何空间预留，并且仍然通过此单个算法调用，确保偶数按升序排列，奇数按降序排列。仔细选择 `evens` 和 `odds` 容器的类型。提示：也许第 17 章中有您可以使用的内容。

练习 20-5：练习 20-3 的解决方案仅使用受限算法。您能仅使用传统的非受限算法做到同样的事情吗？

## 21

## 字符串本地化和正则表达式

## 本章内容

- 如何本地化您的应用程序以触达全球受众
- 如何使用正则表达式进行强大的模式匹配
- 如何使用正则表达式验证字符串、搜索子字符串、查找并替换字符串等

## 本章的 WILEY.COM 下载

请注意，本章的所有代码示例均可作为本书网站 www.wiley.com/go/proc++-6e 上“下载代码”选项卡中本章代码下载的一部分获得。

本章首先讨论本地化，这使您能够编写可针对世界各地不同地区进行本地化的软件。经过适当本地化的应用程序会根据特定国家或地区的规则，以适当的格式显示数字、日期、货币等。

本章的第二部分介绍了正则表达式库，它使对字符串进行模式匹配变得容易。它允许您搜索与给定模式匹配的子字符串，还可以验证、解析和转换字符串。正则表达式非常强大。我建议您使用它们，因为它们比手动编写自己的字符串处理代码更不容易出错。

