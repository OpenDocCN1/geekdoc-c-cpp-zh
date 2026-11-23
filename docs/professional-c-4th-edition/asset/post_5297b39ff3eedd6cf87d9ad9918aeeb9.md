
```
// Adds all the accounts from db to this database.
// Deletes all the accounts from db.
void mergeDatabase(BankDB& db);
private:
std::map<int, BankAccount> mAccounts;
};
```

Here are the implementations of the BankDB methods, with comments explaining the code:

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

You can test the BankDB class with the following code:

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

The output is as follows:

Found account 100
Found account of Scott Kleper
Unable to find account: No account with that number.

## multimap

A multimap is a map that allows multiple elements with the same key. Like maps, multimaps support uniform initialization. The interface is almost identical to the map interface, with the following differences:

- multimaps do not provide operator[] and at(). The semantics of these do not make sense if there can be multiple elements with a single key.
- Inserts on multimaps always succeed. Thus, the multimap::insert() method that adds a single element returns just an iterator instead of a pair.
- The insert_or_assign() and try_emplace() methods supported by map are not supported by a multimap.

> NOTE multimaps allow you to insert identical key/value pairs. If you want to avoid this redundancy, you must check explicitly before inserting a new element.

## multimap Example: Buddy Lists

The trickiest aspect of multimaps is looking up elements. You can't use operator [], because it is not provided. find() isn't very useful because it returns an iterator referring to any one of the elements with a given key (not necessarily the first element with that key).

However, multimaps store all elements with the same key together and provide methods to obtain iterators for this subrange of elements with the same key in the container. The lower_bound() and upper_bound() methods each return a single iterator referring to the first and one-past-the-last elements matching a given key. If there are no elements matching that key, the iterators returned by lower_bound() and upper_bound() will be equal to each other.

If you need to obtain both iterators bounding the elements with a given key, it's more efficient to use equal_range() instead of calling lower_bound() followed by calling upper_bound(). The equal_range() method returns a pair of the two iterators that would be returned by lower_bound() and upper_bound().

> NOTE The lower_bound(), upper_bound(), and equal_range() methods exist for maps as well, but their usefulness is limited because a map cannot have multiple elements with the same key.

Most of the numerous online chat programs allow users to have a “buddy list” or list of friends. The chat program confers special privileges on users in the buddy list, such as allowing them to send unsolicited messages to the user.

One way to implement the buddy lists for an online chat program is to store the information in a multimap. One multimap could store the buddy lists for every user. Each entry in the container stores one buddy for a user. The key is the user and the value is the buddy. For example, if Harry Potter and Ron Weasley had each other on their individual buddy lists, there would be two entries of the form “Harry Potter” maps to “Ron Weasley” and “Ron Weasley” maps to “Harry Potter.” A multimap allows multiple values for the same key, so the same user is allowed multiple buddies.

Here is the BuddyList class definition:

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

Here is the implementation, with comments explaining the code. It demonstrates the use of lower_bound(), upper_bound(), and equal_range():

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
