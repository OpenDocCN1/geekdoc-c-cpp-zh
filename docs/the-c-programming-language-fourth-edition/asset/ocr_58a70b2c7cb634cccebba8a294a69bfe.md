Erase [first:last) of c

```
c.clear()
```

Erase all elements of c

For insert() functions, the result, q, points to the last element inserted. For erase() functions, q points to the element that followed the last element erased.

For containers with contiguous allocation, such as vector and deque, inserting and erasing an element can cause elements to be moved. An iterator pointing to a moved element becomes invalid. An element is moved if its position is after the insertion/deletion point or if all elements are moved because the new size exceeds the previous capacity. For example:

```
vector<int> v {4,3,5,1};
```

```
auto p = v.begin()+2;
```

```
// points to v[2], that is, the 5
```

```
v.push_back(6); // p becomes invalid; v == {4,3,5,1,6}
```

```
p = v.begin()+2; // points to v[2], that is, the 5
```

```
auto p2 = v.begin()+4;
```

```
// p2 points to v[4], that is, the 6
```

ptg10564057

v.erase(v.begin()+3); // v == {4,3,5,6}; p is still valid; p2 is invalid Any operation that adds an element to a vector may cause every element to be reallocated (§13.6.4).

The emplace() operation is used when it is notationally awkward or potentially inefficient to first create an object and then copy (or move) it into a container. For example: void user(list<pair<string,double>>& lst)