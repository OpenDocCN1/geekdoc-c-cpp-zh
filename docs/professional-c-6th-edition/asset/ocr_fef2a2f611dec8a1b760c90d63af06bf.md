```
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

You can test the BankDB class with the following code:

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

The output is as follows:

```
Found account 100
Found account of Scott Kleper
Unable to find account: No account with number 1000.
```

# multimap

A multimap is a map that allows multiple elements with the same key. Like maps, multimaps support uniform initialization. The interface is almost identical to the map interface, with the following differences:

+   multimaps do not provide operator[] and at(). The semantics of these do not make sense if there can be multiple elements with a single key.

+   Inserts on multimaps always succeed. Thus, the multimap::insert() member function that adds a single element returns just an iterator instead of a pair.

+   The insert_or_assign() and try_emplace() member functions supported by map are not supported by multimap.