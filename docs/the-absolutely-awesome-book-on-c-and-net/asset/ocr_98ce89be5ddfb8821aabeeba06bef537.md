It hides the actual memory representation from the consumer. Even if a new block of memory needs to be allocated, it can still be accessed through the unchanged reference to the same instance of List<T>.

The class implements methods for additional common operations (such as adding and removing values) which can be used without having to know the internal details of how the values are stored in memory:

```
```
var list = new List<int> { 1, 2, 3, 4, 5 };
list.Insert(2, 0);
```
```

To avoid new memory allocations whenever an item is inserted into the list, a larger buffer of memory is allocated in advance. As long as some of it is still unused, the insert operation can avoid copying all values and only move the values positioned after the inserted value to make place for it:

![](bbox=[0.11, 0.405, 0.88, 0.535])

Figure 3: Inserting a value into a list

The Time complexity of the Insert operation is still O(n), but at least no memory operations mean less work for the garbage collector.

Adding an item to the end of the list will have the time complexity O(1) in most cases:

```
```
list.Add(6);
```
```

![](bbox=[0.11, 0.755, 0.88, 0.855])

Figure 4: Adding an item to the end of the list