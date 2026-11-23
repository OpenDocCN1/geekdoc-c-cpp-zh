

或者，你可以使用 at() 成员函数，它和 operator[] 一样，如果请求的键存在，则返回映射中该键对应值的引用。如果在映射中找不到请求的键，它会抛出 out_of_range 异常。at() 成员函数在 const 或 const 引用映射上也能正常工作。例如：

```
dataMap.at(1).setValue(200);
```

如果你只想知道某个键的元素是否存在于映射中，可以使用 count() 成员函数。它返回映射中具有给定键的元素数量。对于映射，结果始终是 0 或 1，因为不允许存在重复键的元素。

此外，所有关联容器（有序、无序和平面）都有一个名为 contains() 的成员函数。如果给定键存在于容器中，则返回 true，否则返回 false。有了这个函数，就不再需要使用 count() 来判断某个键是否在关联容器中了。示例如下：

```
auto isKeyInMap { dataMap.contains(1) };
```

## 移除元素

映射允许你在特定迭代器位置移除一个元素，或在给定迭代器范围内移除所有元素，时间复杂度分别为摊销常数时间和对数时间。从客户端角度来看，这两个 erase() 成员函数与顺序容器中的相应函数等效。然而，映射的一个优秀特性是，它还提供了一个版本的 erase() 来移除与给定键匹配的元素。示例如下：

```
map<int, Data> dataMap{
    dataMap[1] = Data{ 4 };
    printLn("There are {} elements with key 1.", dataMap.count(1));
    dataMap.erase(1);
    printLn("There are {} elements with key 1.", dataMap.count(1));
}
```

输出如下：

```
There are 1 elements with key 1.
There are 0 elements with key 1.
```

## 节点

所有有序和无序关联容器都是基于节点的数据结构。标准库以节点句柄的形式提供对节点的直接访问。确切类型未指定，但每个容器都有一个名为 node_type 的类型别名，用于指定该容器的节点句柄类型。节点句柄只能被移动，并且是存储在节点中的元素的所有者。它提供对键和值的读写访问。

可以使用 extract() 成员函数将节点从关联容器中提取为节点句柄，可以基于给定的迭代器位置或给定的键。从容器中提取节点会将其从容器中移除，因为返回的节点句柄是提取元素的唯一所有者。

提供了新的 insert() 重载，允许你将节点句柄插入到容器中。

通过使用 extract() 提取节点句柄并使用 insert() 插入节点句柄，你可以在不涉及任何复制或移动的情况下，有效地将数据从一个关联容器转移到另一个关联容器。你甚至可以将节点从映射转移到多重映射，从集合转移到多重集合。延续上一节的示例，以下代码片段将键为 1 的节点从 dataMap 转移到名为 dataMap2 的第二个映射：

```
map<int, Data> dataMap2;
auto extractedNode { dataMap.extract (1) };
dataMap2.insert (move (extractedNode));
```

最后两行可以合并为一行：

```
dataMap2.insert (dataMap.extract (1));
```

还有一个额外操作可用于将一个关联容器的所有节点移动到另一个关联容器：merge()。那些无法移动的节点（例如，会导致目标容器中出现不允许重复项的重复项）将保留在源容器中。示例如下：

```
map<int, int> src = {{1, 11}, {11, 22}, {22, 33}};
map<int, int> dst = {{2, 22}, {3, 33}, {4, 44}, {5, 55}};
dst.merge (src);
printLn("src = {}"s, src); // src = {2: 22}
printLn("dst = {}"s, dst); // dst = {1: 11, 2: 22, 3: 33, 4: 44, 5: 55}
```

合并操作后，src 仍然包含一个元素 {2: 22}，因为目标中已经包含这样的元素，因此无法移动。

## 映射示例：银行账户

你可以使用映射实现一个简单的银行账户数据库。一种常见的模式是将键设为存储在映射中的类或结构体的一个字段。在这种情况下，键是账户号码。以下是简单的 BankAccount 和 BankDB 类：

```
export class BankAccount final
{
public:
    explicit BankAccount(int accountNumber, std::string name)
        : m_accountNumber { accountNumber }, m_clientName { std::move (name) } {}

    void setAccountNumber(int accountNumber)
    {
        m_accountNumber = accountNumber;
    }

    int getAccountNumber() const { return m_accountNumber; }

    void setClientName(std::string name)
    {
        m_clientName = std::move(name);
    }

    const std::string& getClientName() const { return m_clientName; }

private:
    int m_accountNumber;
    std::string m_clientName;
};
```

```
export class BankDB final
{
public:
    // Adds account to the bank database. If an account exists already
    // with that account number, the new account is not added. Returns true
    // if the account is added, false if it's not.
    bool addAccount(const BankAccount& account);

    // Removes the account with accountNumber from the database.
    void deleteAccount(int accountNumber);

    // Returns a reference to the account represented
    // by its account number or the client name.
    // Throws out_of_range if the account is not found.
    BankAccount& findAccount(int accountNumber);
    BankAccount& findAccount(std::string_view name);

    // Adds all the accounts from db to this database.
    // Deletes all the accounts from db.
    void mergeDatabase(BankDB& db);

private:
    std::map<int, BankAccount> m_accounts;
};
```

以下是 BankDB 成员函数的实现，附有解释代码的注释：

```
bool BankDB::addAccount(const BankAccount& account)
{
    // Do the actual insert, using the account number as the key.
    auto res { m_accounts.emplace(account.getAccountNumber(), account) };
    // or: auto res { m_accounts.insert(
    //      pair { account.getAccountNumber(), account } )};

    // Return the bool field of the pair specifying success or failure.
    return res.second;
}
```

```
void BankDB::deleteAccount(int accountNumber)
{
    m_accounts.erase(accountNumber);
}
```

```
BankAccount& BankDB::findAccount(int accountNumber)
{
    // Finding an element via its key can be done with find().
    auto it { m_accounts.find(accountNumber) };
    if (it == end(m_accounts)) {
        throw out_of_range { format("No account with number {}.", accountNumber) };
    }

    // Remember that iterators into maps refer to pairs of key/value.
    return it->second;
}
```

```
BankAccount& BankDB::findAccount(string_view name)
{
    // Finding an element by a non-key attribute requires a linear
    // search through the elements. The following uses structured bindings.
    for (auto& [accountNumber, account] : m_accounts) {
        if (account.getClientName() == name) {
            return account; // found it!
        }
    }
    throw out_of_range { format("No account with name '{0}'.", name) };
}

void BankDB::mergeDatabase(BankDB& db)
{
    // Use merge().
    m_accounts.merge(db.m_accounts);
    // Or: m_accounts.insert(begin(db.m_accounts), end(db.m_accounts));

    // Now clear the source database.
    db.m_accounts.clear();
}
```

你可以使用以下代码测试 BankDB 类：

```
BankDB db;
db.addAccount(BankAccount { 100, "Nicholas Solter" });
db.addAccount(BankAccount { 200, "Scott Kleper" });

try {
    auto& account { db.findAccount(100) };
    print("Found account 100");
    account.setClientName("Nicholas A Solter");

    auto& account2 { db.findAccount("Scott Kleper") };
    print("Found account of Scott Kleper");

    auto& account3 { db.findAccount(1000) };
} catch (const out_of_range& caughtException) {
    print("Unable to find account: {0}", caughtException.what());
}
```

输出如下：

```
Found account 100
Found account of Scott Kleper
Unable to find account: No account with number 1000.
```

## 多重映射

多重映射是一种允许具有相同键的多个元素的映射。与映射一样，多重映射支持统一初始化。其接口与映射接口几乎相同，有以下区别：

- 多重映射不提供 operator[] 和 at()。如果存在具有单个键的多个元素，这些函数的语义就没有意义。
- 对多重映射的插入操作始终成功。因此，添加单个元素的 multimap::insert() 成员函数仅返回一个迭代器，而不是一个 pair。
- 映射支持的 insert_or_assign() 和 try_emplace() 成员函数，多重映射不支持。

