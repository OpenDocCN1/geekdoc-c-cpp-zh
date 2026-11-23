

```
// Adds all the accounts from db to this database.
// Deletes all the accounts from db.
void mergeDatabase(BankDB& db);
private:
std::map<int, BankAccount> mAccounts;
};
```

以下是 BankDB 方法的实现，附有解释代码的注释：

```
bool BankDB::addAccount(const BankAccount& acct)
{
  // Do the actual insert, using the account number as the key
  auto res = mAccounts.emplace(acct.getAcctNum(), acct);
  // or: auto res = mAccounts.insert(make_pair(acct.getAcctNum(), acct));
  // Return the bool field of the pair specifying success or failure
  return res.second;
}
```

```
void BankDB::deleteAccount(int acctNum)
{
  mAccounts.erase(acctNum);
}
```

```
BankAccount& BankDB::findAccount(int acctNum)
{
  // Finding an element via its key can be done with find()
  auto it = mAccounts.find(acctNum);
  if (it == end(mAccounts)) {
    throw out_of_range("No account with that number.");
  }
  // Remember that iterators into maps refer to pairs of key/value
  return it->second;
}
```

```
BankAccount& BankDB::findAccount(string_view name)
{
  // Finding an element by a non-key attribute requires a linear
  // search through the elements. Uses C++17 structured bindings.
  for (auto& [acctNum, account] : mAccounts) {
    if (account.getClientName() == name) {
      return account; // found it!
    }
  }
  // If your compiler doesn't support the above C++17 structured
  // bindings yet, you can use the following implementation
  // for (auto& p : mAccounts) {
  //   if (p.second.getClientName() == name) { return p.second; }
  // }
  throw out_of_range("No account with that name.");
}
```

```
void BankDB::mergeDatabase(BankDB& db)
{
    // Use C++17 merge().
    mAccounts.merge(db.mAccounts);
    // Or: mAccounts.insert(begin(db.mAccounts), end(db.mAccounts));

    // Now clear the source database.
    db.mAccounts.clear();
}
```

您可以使用以下代码测试 BankDB 类：

```
BankDB db;
db.addAccount(BankAccount(100, "Nicholas Solter"));
db.addAccount(BankAccount(200, "Scott Kleper"));

try {
    auto& acct = db.findAccount(100);
    cout << "Found account 100" << endl;
    acct.setClientName("Nicholas A Solter");

    auto& acct2 = db.findAccount("Scott Kleper");
    cout << "Found account of Scott Kleper" << endl;

    auto& acct3 = db.findAccount(1000);
} catch (const out_of_range& caughtException) {
    cout << "Unable to find account: " << caughtException.what() << endl;
}
```

输出如下：

找到账户 100
找到 Scott Kleper 的账户
无法找到账户：没有该编号的账户。

## multimap

multimap 是一种允许具有相同键的多个元素的映射。像映射一样，multimap 支持统一初始化。接口几乎与映射接口相同，有以下区别：

- multimap 不提供 operator[] 和 at()。如果存在多个元素共享同一个键，则这些操作的语义没有意义。
- 对 multimap 的插入操作总是成功。因此，添加单个元素的 multimap::insert() 方法仅返回一个迭代器，而不是一个 pair。
- map 支持的 insert_or_assign() 和 try_emplace() 方法在 multimap 中不受支持。

> 注意 multimap 允许插入相同的键/值对。如果要避免这种冗余，必须在插入新元素之前显式检查。

## multimap 示例：伙伴列表

multimap 最棘手的方面是查找元素。不能使用 operator []，因为它未提供。find() 不是很有用，因为它返回指向具有给定键的任意一个元素的迭代器（不一定是具有该键的第一个元素）。

但是，multimap 将具有相同键的所有元素存储在一起，并提供方法来获取容器中具有相同键的这组元素的迭代器。lower_bound() 和 upper_bound() 方法各返回一个单一迭代器，分别指向匹配给定键的第一个元素和最后一个元素之后的位置。如果没有匹配该键的元素，则 lower_bound() 和 upper_bound() 返回的迭代器将相互相等。

如果需要获取具有给定键的元素范围的两个迭代器，使用 equal_range() 比先调用 lower_bound() 再调用 upper_bound() 更高效。equal_range() 方法返回 lower_bound() 和 upper_bound() 将返回的两个迭代器组成的 pair。

> 注意 lower_bound()、upper_bound() 和 equal_range() 方法也适用于 map，但它们的用处有限，因为 map 不能有多个具有相同键的元素。

大多数在线聊天程序允许用户拥有“伙伴列表”或好友列表。聊天程序会授予伙伴列表中的用户特殊权限，例如允许他们向用户发送未经请求的消息。

实现在线聊天程序伙伴列表的一种方法是将信息存储在 multimap 中。一个 multimap 可以存储每个用户的伙伴列表。容器中的每个条目存储一个用户的一个伙伴。键是用户，值是伙伴。例如，如果 Harry Potter 和 Ron Weasley 互相在各自的伙伴列表中，则会有两个条目，形式为“Harry Potter” 映射到 “Ron Weasley” 和 “Ron Weasley” 映射到 “Harry Potter”。multimap 允许同一个键有多个值，因此同一个用户可以拥有多个伙伴。

以下是 BuddyList 类定义：

```
class BuddyList final
{
public:
    // Adds buddy as a friend of name.
    void addBuddy(const std::string& name, const std::string& buddy);
    // Removes buddy as a friend of name.
    void removeBuddy(const std::string& name, const std::string& buddy);
    // Returns true if buddy is a friend of name, false otherwise.
    bool isBuddy(const std::string& name, const std::string& buddy) const;
    // Retrieves a list of all the friends of name.
    std::vector<std::string> getBuddies(const std::string& name) const;
private:
    std::multimap<std::string, std::string> mBuddies;
};
```

以下是实现，附有解释代码的注释。它演示了 lower_bound()、upper_bound() 和 equal_range() 的使用：

```
void BuddyList::addBuddy(const string& name, const string& buddy)
{
    // Make sure this buddy isn't already there. We don't want
    // to insert an identical copy of the key/value pair.
    if (!isBuddy(name, buddy)) {
        mBuddies.insert({ name, buddy }); // Using initializer_list
    }
}
```

```
void BuddyList::removeBuddy(const string& name, const string& buddy)
{
    // Obtain the beginning and end of the range of elements with
    // key 'name'. Use both lower_bound() and upper_bound() to demonstrate
    // their use. Otherwise, it's more efficient to call equal_range().
    auto begin = mBuddies.lower_bound(name); // Start of the range
    auto end = mBuddies.upper_bound(name); // End of the range

    // Iterate through the elements with key 'name' looking
    // for a value 'buddy'. If there are no elements with key 'name',
    // begin equals end, so the loop body doesn't execute.
    for (auto iter = begin; iter != end; ++iter) {
        if (iter->second == buddy) {
            // We found a match! Remove it from the map.
            mBuddies.erase(iter);
            break;
        }
    }
}
```

```
bool BuddyList::isBuddy(const string& name, const string& buddy) const
{
    // Obtain the beginning and end of the range of elements with
    // key 'name' using equal_range(), and C++17 structured bindings.
    auto [begin, end] = mBuddies.equal_range(name);

    // Iterate through the elements with key 'name' looking
    // for a value 'buddy'.
    for (auto iter = begin; iter != end; ++iter) {
        if (iter->second == buddy) {
            // We found a match!
            return true;
        }
    }

    // No matches
    return false;
}
```

```
vector<string> BuddyList::getBuddies(const string& name) const
{
    // Obtain the beginning and end of the range of elements with
    // key 'name' using equal_range(), and C++17 structured bindings.
```

