```
15. printf("\n");
16. }
```

# Hash-Table

The Hash-Table is another data structure that can be used for symbol table implementation. Below Hash-Table diagram, we can see the name of that person is taken as the key, and their meaning is the value of the search. The first key is converted into a hash code by passing it to appropriate hash function. Inside hash function the size of Hash-Table is also passed, which is used to find the actual index where values will be stored. Finally, the value that is meaning of name is stored in the Hash-Table, or you can store a reference to the string which store meaning can be stored into the Hash-Table.

![](bbox=[0.112, 0.4, 0.885, 0.68])

Hash-Table has an excellent lookup of O(1).

Let us suppose we want to implement autocomplete the box feature of Google search. When you type some string to search in google, it propose some complete string even before you have done typing. BST cannot solve this problem as related strings can be in both right and left subtree.

The Hash-Table is also not suited for this job. One cannot perform a partial