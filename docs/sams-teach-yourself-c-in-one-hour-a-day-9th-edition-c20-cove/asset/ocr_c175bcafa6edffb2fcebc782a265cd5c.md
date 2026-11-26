# Output

```
Angelina Jolie: +1 745 641 314
Angi Merkel: +49 23456 5466
Bill Gates: +1 97 7897 8799 8
John Travolta: 91 234 4564 789
Oprah Winfrey: +1 7889 879 879
Vlad Putin: +7 6645 4564 797

Enter a name you wish to delete: John Travolta
Displaying contents after erasing John Travolta
Angelina Jolie: +1 745 641 314
Angi Merkel: +49 23456 5466
Bill Gates: +1 97 7897 8799 8
Oprah Winfrey: +1 7889 879 879
Vlad Putin: +7 6645 4564 797
```

# Analysis

This example is similar to Listing 18.7, which sorted a `std::list` in alphabetical order; however, in the case of `std::set`, the sort happens on insertion. As the output here indicates, you don't need to invoke any function to ensure that elements in the set are sorted because they're sorted on insertion, using the operator `<`, which is implemented in Lines 36 through 39. You give the user the choice to delete an entry, and Line 63 demonstrates the call to `find()` to locate that entry, which is deleted in Line 66 using `erase()`.

# Tip

This implementation of the telephone directory is based on the STL `set` class and therefore does not allow for multiple entries containing the same value. If you need your implementation of the directory to allow two people with the same name to be stored, you should instead use the STL `multiset` class. The code in Listing 19.5 would still work correctly if `setContacts` were a multiset. To make further use of the `multiset` class's capability to store multiple entries of the same value, you use the `count()` member function to determine the number of items that hold a particular value.

# Pros and Cons of Using STL set and multiset

The STL `set` and `multiset` classes provide significant advantages in applications that need frequent lookups because their contents are sorted, and it's therefore quicker to locate items in