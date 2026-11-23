

const std::bitset<kNumChannels>& channels);
// Removes the specified package from the database.
void removePackage(std::string_view packageName);
// Retrieves the channels of a given package.
const std::bitset<kNumChannels>& getPackage(
std::string_view packageName) const;
// Adds customer to database with initial channels found in package.
// Throws out_of_range if the package name is invalid.
// Throws invalid_argument if the customer is already known.
void newCustomer(std::string_view name, std::string_view packageName);
// Adds customer to database with given initial channels.
// Throws invalid_argument if the customer is already known.
void newCustomer(std::string_view name,
const std::bitset<kNumChannels>& channels);
// Adds the channel to the customers profile.
// Throws invalid_argument if the customer is unknown.
void addChannel(std::string_view name, int channel);
// Removes the channel from the customers profile.
// Throws invalid_argument if the customer is unknown.
void removeChannel(std::string_view name, int channel);
// Returns the channels subscribed to by the customer.
// Throws out_of_range if the package name is invalid.
// Throws invalid_argument if the customer is unknown.
void addPackageToCustomer(std::string_view name,
std::string_view package);
// Removes the specified customer from the database.
void deleteCustomer(std::string_view name);
// Retrieves the channels to which a customer subscribes.
// Throws invalid_argument if the customer is unknown.
const std::bitset<kNumChannels>& getCustomerChannels(
std::string_view name) const;
private:
// Retrieves the channels for a customer. (non-const)
// Throws invalid_argument if the customer is unknown.
std::bitset<kNumChannels>& getCustomerChannelsHelper(
std::string_view name);
using MapType = std::map<std::string, std::bitset<kNumChannels>>;
MapType mPackages, mCustomers;
};
```

以下是所有方法的实现，并附有解释代码的注释：

```
void CableCompany::addPackage(string_view packageName,
const std::bitset<kNumChannels>& channels)
{
mPackages.emplace(packageName, channels);
}
```

```
void CableCompany::removePackage(string_view packageName)
{
    mPackages.erase(packageName.data());
}
```

```
const bitset<kNumChannels>& CableCompany::getPackage(
    string_view packageName) const
{
    // Get a reference to the specified package.
    auto it = mPackages.find(packageName.data());
    if (it == end(mPackages)) {
        // That package doesn't exist. Throw an exception.
        throw out_of_range("Invalid package");
    }
    return it->second;
}
```

```
void CableCompany::newCustomer(string_view name, string_view package)
{
    // Get the channels for the given package.
    auto& packageChannels = getPackage(package);
    // Create the account with the bitset representing that package.
    newCustomer(name, packageChannels);
}
```

```
void CableCompany::newCustomer(string_view name,
    const bitset<kNumChannels>& channels)
{
    // Add customer to the customers map.
    auto result = mCustomers.emplace(name, channels);
    if (!result.second) {
        // Customer was already in the database. Nothing changed.
        throw invalid_argument("Duplicate customer");
    }
}
```

```
void CableCompany::addChannel(string_view name, int channel)
{
    // Get the current channels for the customer.
    auto& customerChannels = getCustomerChannelsHelper(name);
    // We found the customer; set the channel.
    customerChannels.set(channel);
}
```

```
void CableCompany::removeChannel(string_view name, int channel)
{
    // Get the current channels for the customer.
    auto& customerChannels = getCustomerChannelsHelper(name);
    // We found this customer; remove the channel.
    customerChannels.reset(channel);
}
```

```
void CableCompany::addPackageToCustomer(string_view name, string_view package)
{
    // Get the channels for the given package.
    auto& packageChannels = getPackage(package);

    // Get the current channels for the customer.
    auto& customerChannels = getCustomerChannelsHelper(name);
    // Or use the package to add to the customer's existing channels.
    customerChannels |= packageChannels;
}
```

```
void CableCompany::deleteCustomer(string_view name)
{
    mCustomers.erase(name.data());
}
```

```
const bitset<kNumChannels>& CableCompany::getCustomerChannels(
    string_view name) const
{
    // Use const_cast() to forward to getCustomerChannelsHelper()
    // to avoid code duplication.
    return const_cast<CableCompany*>(this)->getCustomerChannelsHelper(name);
}
```

```
bitset<kNumChannels>& CableCompany::getCustomerChannelsHelper(
    string_view name)
{
    // Find a reference to the customer.
    auto it = mCustomers.find(name.data());
    if (it == end(mCustomers)) {
        throw invalid_argument("Unknown customer");
    }

    // Found it.
    // Note that 'it' is a reference to a name/bitset pair.
    // The bitset is the second field.
    return it->second;
}
```

最后，这里是一个演示如何使用 CableCompany 类的简单程序：

```
CableCompany myCC;
auto basic_pkg = "1111000000";
auto premium_pkg = "1111111111";
auto sports_pkg = "0000100111";

myCC.addPackage("basic", bitset<kNumChannels>(basic_pkg));
myCC.addPackage("premium", bitset<kNumChannels>(premium_pkg));
myCC.addPackage("sports", bitset<kNumChannels>(sports_pkg));

myCC.newCustomer("Marc G.", "basic");
myCC.addPackageToCustomer("Marc G.", "sports");
cout << myCC.getCustomerChannels("Marc G.") << endl;
```

输出如下：

```
1111100111
```

## 摘要

本章介绍了标准库容器，并展示了说明这些容器多种用途的示例代码。希望你能体会到 `vector`、`deque`、`list`、`forward_list`、`array`、`stack`、`queue`、`priority_queue`、`map`、`multimap`、`set`、`multiset`、`unordered_map`、`unordered_multimap`、`unordered_set`、`unordered_multiset`、`string` 和 `bitset` 的强大功能。即使你不立即将它们纳入程序中，也应该将它们铭记于心，以备将来的项目使用。

现在你已经熟悉了容器，下一章将通过讨论通用算法来展示标准库的真正威力。

## 18

## 掌握标准库算法

### 本章内容

- 算法详解
- Lambda 表达式详解
- 函数对象详解
- 标准库算法的细节
- 更大的示例：审计选民登记

### 本章 WROX.COM 下载

请注意，本章的所有代码示例均可在本书网站 www.wrox.com/go/proc++4e 的“下载代码”选项卡中，作为本章代码下载的一部分获得。

如第 17 章所示，标准库提供了一组令人印象深刻的通用数据结构。大多数库到此为止。然而，标准库还包含一组额外的通用算法，这些算法（在少数例外情况下）可以应用于任何容器中的元素。使用这些算法，你可以查找、排序和处理容器中的元素，并执行许多其他操作。算法的优点在于，它们不仅独立于底层元素的类型，也独立于其操作的容器的类型。算法仅使用迭代器接口来完成工作。

许多算法接受回调，回调可以是函数指针，也可以是表现得像函数指针的东西，例如重载了 `operator()` 的对象，或内联 Lambda 表达式。重载 `operator()` 的类称为函数对象，或仿函数。

幸运的是，标准库提供了一组可用于为算法创建回调对象的类。

## 算法概述

算法背后的“魔力”在于，它们作用于迭代器中介体，而不是作用于容器本身。这样一来，它们就不与特定的容器实现绑定。所有标准库算法都实现为函数模板，其中模板类型参数通常是迭代器类型。迭代器本身作为参数传递给函数。模板化函数通常可以从函数参数推导模板类型，因此你通常可以像调用普通函数一样调用算法，而不必将其视为模板。

迭代器参数通常是迭代器范围。如第 17 章所述，对于大多数容器，迭代器范围是半开区间，即包含范围内的第一个元素，但不包括最后一个元素。结束迭代器实际上是一个“越过末尾”的标记。

算法对传递给它们的迭代器提出了某些要求。例如，`copy_backward()` 是需要双向迭代器的算法示例，`stable_sort()` 是需要随机访问迭代器的算法示例。这意味着，此类算法无法用于不提供必要迭代器的容器。`forward_list` 是仅支持正向迭代器（不支持双向或随机访问迭代器）的容器示例；因此，`copy_backward()` 和 `stable_sort()` 无法用于 `forward_list`。

大多数算法定义在 `<algorithm>` 头文件中，而一些数值算法定义在 `<numeric>` 中。它们都位于 `std` 命名空间中。

理解算法的最佳方法是先查看一些示例。在了解其中几个算法的工作原理后，学习其他算法就很容易了。本节详细介绍了 `find()`、`find_if()` 和 `accumulate()` 算法。以下部分将介绍 Lambda 表达式和函数对象，并通过代表性示例讨论每类算法。

## find 和 find_if 算法

`find()` 在迭代器范围中查找特定元素。你可以对任何容器类型中的元素使用它。它返回指向找到的元素的迭代器，或者在未找到元素的情况下返回范围的结束迭代器。请注意，传递给 `find()` 调用的范围不必是容器中元素的完整范围；它可以是子集。

> 警告 如果 `find()` 未能找到元素，它将返回与函数调用中指定的结束迭代器相等的迭代器，而不是底层容器的结束迭代器。

