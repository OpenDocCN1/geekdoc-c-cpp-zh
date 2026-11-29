```
std::forward_list<int> 1;
...
std::cout << "1_size(): " << std::distance(1.begin(), 1.end())
<< std::endl;
```

But note that `distance()` is a call with linear complexity here.

See Table 7.28 for a complete list of the nonmodifying operations of forward lists and Section 7.1.2, page 254, for more details about the other operations.

| Operation | Effect |
| :--- | :--- |
| `c.empty()` | Returns whether the container is empty |
| `c.max_size()` | Returns the maximum number of elements possible |
| `c1 == c2` | Returns whether c1 is equal to c2(calls == for the elements) |
| `c1 != c2` | Returns whether c1 is not equal to c2(equivalent to !(c1==c2)) |
| `c1 < c2` | Returns whether c1 is less than c2 |
| `c1 > c2` | Returns whether c1 is greater than c2(equivalent to c2<c1) |
| `c1 <= c2` | Returns whether c1 is less than or equal to c2(equivalent to !(c2<c1)) |
| `c1 >= c2` | Returns whether c1 is greater than or equal to c2(equivalent to !(c1<c2)) |

# Assignments

Forward lists also provide the usual assignment operations for sequence containers (Table 7.29). As usual, the insert operations match the constructors to provide different sources for initialization (see Section 7.1.2, page 254, for details).

| Operation | Effect |
| :--- | :--- |
| `c = c2` | Assigns all elements of c2 to c |
| `c = rv` | Move assigns all elements of the rvalue rv to c (since C++11) |
| `c = initlist` | Assigns all elements of the initializer list initlist to c (since C++11) |
| `c.assign(n,elem)` | Assigns n copies of element elem |
| `c.assign(beg,end)` | Assigns the elements of the range [beg,end) |
| `c.assign(initlist)` | Assigns all the elements of the initializer list initlist |
| `c1.swap(c2)` | Swaps the data of c1 and c2 |
| `swap(c1,c2)` | Swaps the data of c1 and c2 |