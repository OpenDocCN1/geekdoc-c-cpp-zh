

用于存储没有显式键，但你希望以排序顺序保存并支持快速插入、查找和删除的信息。

`set` 提供的接口与 `map` 几乎完全相同。主要区别在于 `set` 不提供 `operator[]()`。

请注意，`set` 也支持 C++11 统一初始化。

虽然标准没有明确说明，但大多数实现将 `set` 的 `iterator` 设为与 `const_iterator` 相同，因此你无法通过 `iterator` 修改 `set` 的元素。即使你的 STL 版本允许你通过 `iterator` 修改 `set` 元素，也应避免这样做，因为在容器中修改元素会破坏顺序。

## set 示例：访问控制列表

在计算机系统中实现基本安全的一种方法是通过访问控制列表。系统中的每个实体（如文件或设备）都有一个拥有访问该实体权限的用户列表。通常只有拥有特殊权限的用户才能将用户添加到或从实体的权限列表中移除。在内部，`set` 容器提供了一种表示访问控制列表的简便方法。你可以为每个实体使用一个 `set`，其中包含所有允许访问该实体的用户名。

以下是一个简单访问控制列表的 `class` 定义：

![](img/54b594caaf7430c479dc1b5dd490a4e6_473_0.png)

```
using std::set;
using std::string;
using std::list;
using std::initializer_list;

class AccessList
{
public:
    // Default constructor
    // AccessList()
    //     // Constructor to support C++11 uniform initialization.
    AccessList(const initializer_list<string>& initlist);
    // Adds the user to the permissions list.
    void addUser(const string& user);
    // Removes the user from the permissions list.
    void removeUser(const string& user);
    // Returns true if the user is in the permissions list.
    bool isAllowed(const string& user) const;
    // Returns a list of all the users who have permissions.
    list<string> getAllUsers() const;
protected:
    set<string> m_allowed;
};
```

以下是方法定义：

![](img/54b594caaf7430c479dc1b5dd490a4e6_474_0.png)

```
AccessList::AccessList(const initializer_list<string>& initlist)
{
    for (auto& user : initlist) {
        addUser(user);
    }
}

void AccessList::addUser(const string& user)
{
    m_allowed.insert(user);
}

void AccessList::removeUser(const string& user)
{
    m_allowed.erase(user);
}

bool AccessList::isAllowed(const string& user) const
{
    return (m_allowed.count(user) == 1);
}

list<string> AccessList::getAllUsers() const
{
    list<string> users;
    users.insert(users.end(), m_allowed.begin(), m_allowed.end());
    return users;
}
```

来自 AccessControlList\AccessList.cpp 的代码片段

最后，这是一个简单的测试程序：

![](img/54b594caaf7430c479dc1b5dd490a4e6_474_1.png)

```
AccessList fileX = {"nsolter", "klep", "baduser"};
fileX.removeUser("baduser");
if (fileX.isAllowed("nsolter")) {
    cout << "nsolter has permissions" << endl;
}
if (fileX.isAllowed("baduser")) {
    cout << "baduser has permissions" << endl;
}
auto users = fileX.getAllUsers();
for (auto& user : users) {
    cout << user << " ";
}
```

来自 AccessControlList\AccessListTest.cpp 的代码片段

该程序的输出如下：

```
nsolter has permissions
klep nsolter
```

前面的示例使用了一些 C++11 特性。`AccessList` 类的一个构造函数使用 `initializer_list` 作为参数，因此你可以使用 C++11 统一初始化语法，如测试程序中初始化变量 `fileX` 所示。该示例还使用了 C++11 范围基于的 `for` 循环和 `auto` 关键字。

## multiset

`multiset` 与 `set` 的关系，就像 `multimap` 与 `map` 的关系一样。`multiset` 支持 `set` 的所有操作，但它允许容器中同时存储多个相互相等的元素。我们没有展示 `multiset` 的示例，因为它与 `set` 和 `multimap` 非常相似。

## C++11 无序关联容器/哈希表

C++11 向 STL 添加了一种新的容器，称为 _无序关联容器_ 或 _哈希表_。共有四种：`unordered_map`、`unordered_multimap`、`unordered_set` 和 `unordered_multiset`。前面讨论的 `map`、`multimap`、`set` 和 `multiset` 容器会对其元素进行排序，而这些新的无序变体则不会对元素排序。如果你不需要排序，请使用新的无序关联容器，因为平均而言它们具有更快的插入、删除和查找速度。

如第 11 章容器概述中所述，更好的名称本可以是 `hash_map`、`hash_set` 等等。不幸的是，在 C++11 之前，哈希表并不是 C++ 标准库的一部分，这意味着许多第三方库自己实现了哈希表，并使用带有 `hash` 前缀的名称，如 `hash_map`。因此，C++ 标准委员会决定使用前缀 _无序_ 而不是 _哈希_ 以避免名称冲突。

## 哈希函数

新容器也被称为 _哈希表_。这是因为这些新容器的实现使用了所谓的 _哈希函数_。实现通常由某种数组组成，数组中的每个元素称为一个 _桶_。每个桶都有一个特定的数值索引，如 0、1、2 一直到最后一个桶。哈希函数将键转换为桶索引。与该键关联的值随后存储在该桶中。哈希函数的结果并不总是唯一的。两个或多个键哈希到同一桶索引的情况称为 _冲突_。处理冲突有许多方法，例如二次再哈希、线性链接等。有兴趣的读者可参阅附录 B 中算法与数据结构部分的参考文献之一。STL 标准没有指定需要哪种冲突处理算法，但大多数当前实现都选择通过线性链接来解决冲突。使用线性链接时，桶不直接包含与键关联的数据值，而是包含指向链表的指针。该链表包含该特定桶的所有数据值。图 12-1 展示了此过程的工作原理。

![](img/54b594caaf7430c479dc1b5dd490a4e6_476_0.png)

## 图 12-1

在图 12-1 中，对键 “Marc G.” 和 “Zulija N.” 应用哈希函数后得到了相同的桶索引 128。该桶随后指向一个包含键 “Marc G.” 和 “Zulija N.” 及其关联数据值的链表。从图 12-1 也可以清楚地看出基于键的查找是如何工作的以及其复杂度是多少。查找会调用一次哈希函数来计算桶索引，然后执行一个或多个相等操作以在链表中找到正确的键。这表明与普通映射的查找相比，查找速度可能快得多，但这完全取决于冲突的数量。

哈希函数的选择非常重要。不产生冲突的哈希函数被称为“完美哈希”。完美哈希的查找时间是常数；普通哈希的查找时间平均接近 1，与元素数量无关。随着冲突数量的增加，查找时间增加，从而降低性能。可以通过增大基本哈希表大小来减少冲突，但你需要考虑缓存大小。

通常，默认哈希函数适用于大多数目的。即使键集是固定且已知的，创建完美哈希也并非易事。即使修改普通哈希也不是初学者能胜任的任务！

## unordered_map

`unordered_map` 在 `<unordered_map>` 头文件中定义为如下类模板：

```
template <class Key,
         class T,
         class Hash = hash<Key>,
         class Pred = std::equal_to<Key>,
         class Alloc = std::allocator<std::pair<const Key, T> > >
class unordered_map;
```

