The next table shows the available thread-safe collection classes:

| Thread-safe Collection class | Description |
|---|---|
| BlockingCollection | Provides blocking and bounding capabilities |
| ConcurrentBag | Unordered collection of objects |
| ConcurrentDictionary | Key and value pairs accessed by multiple threads |
| ConcurrentQueue | First in-first out Collection |
| ConcurrentStack | Last in-first our Collection |
| OrderablePartitioner | Splits orderable data into multiple partitions |
| Partitioner | Provides common partitioning strategies |

Table 6.3: Thread-safe Collection classes

Some examples are as follow.

# BlockingCollection

A BlockingCollection is a thread-safe collection. With it we can have multiple threads add and remove data concurrently. Create a new BlockingCollection instance:

```
```
BlockingCollection<int> bColl = new BlockingCollection<int>
(new ConcurrentBag<int>(), 10); //Set maximum items to 10 for
boundedCapacity parameter
```
```

Adding new items can be done in two ways:

+   1. Add
+   2. TryAdd

An example of Add:

```
```
BlockingCollection<int> bColl = new BlockingCollection<int>
(2);
bColl.Add(1);
bColl.Add(2); //Add two items to collection
```
```

An example of TryAdd:

```
```
BlockingCollection<int> bColl = new BlockingCollection<int>
(2);
```
```