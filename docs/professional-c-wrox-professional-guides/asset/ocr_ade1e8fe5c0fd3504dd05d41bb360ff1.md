You can test the BankDB class with the following code:

```
BankDB db;
db.addAccount( BankAccount( 100, "Nicholas Solter" ) );
db.addAccount( BankAccount( 200, "Scott Kleper" ) );
try {
    auto acct = db.findAccount( 100 );
    auto << "Found account 100" << endl;
    acct.setClientName( "Nicholas A Solter" );
    auto acct2 = db.findAccount( "Scott Kleper" );
    cout << "Found account of Scott Kleper" << endl;
    auto acct3 = db.findAccount( 1000 );
} catch ( const out_of_range& ) {
    cout << "Unable to find account" << endl;
}
```

Code snippet from BankAccount\BankDBTest.cpp

The output should be as follows:

Found account 100
Found account of Scott Kelper
Unable to find account

# multimap

The multimap is a map that allows multiple elements with the same key. Like maps, multimaps support the C++11 uniform initialization. The interface is almost identical to the map interface, with the following changes:

+   multimaps do not provide operator[]. The semantics of this operator does not make sense if there can be multiple elements with a single key.

+   Inserts on multimaps always succeed. Thus, the multimap insert() method that adds a single element returns only an iterator.

> multimaps allow you to insert identical key/value pairs. If you want to avoid this redundancy, you must check explicitly before inserting a new element.

The trickiest aspect of multimaps is looking up elements. You can't use operator[], because it is not provided. find() isn't very useful because it returns an iterator referring to any one of the elements with a given key (not necessarily the first element with that key).

However, multimaps store all elements with the same key together and provide methods to obtain iterators for this subrange of elements with the same key in the container. The lower_bound() and upper_bound() methods each return a single iterator referring to the first and one-past-the-last elements matching a given key. If there are no elements matching that key, the iterators returned by lower_bound() and upper_bound() will be equal to each other.