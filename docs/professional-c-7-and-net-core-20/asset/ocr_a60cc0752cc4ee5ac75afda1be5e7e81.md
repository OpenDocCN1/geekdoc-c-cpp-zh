If there are multiple big-O values in a cell, the reason is that if a collection needs to be resized, resizing takes a while. For example, with the List<T> class, adding items needs O(1). If the capacity of the collection is not large enough and the collection needs to be resized, the resize requires O(n) time. The larger the collection, the longer the resize operation takes. It's best to avoid resizes by setting the capacity of the collection to a value that can hold all the elements.

If the table cell contains n/a, the operation is not applicable with this collection type.

| COLLECTION | ADD | INSERT | REMOVE | ITEM | SORT | FIND |
|---|---|---|---|---|---|---|
| List<T> | O(1) or O(n) if the collection must be resized | O(n) | O(n) | O(1) | O (n log n), worst case O(n ^ 2) | O(n) |
| Stack<T> | Push, O(1), or O(n) if the stack must be resized | n/a | Pop, O(1) | n/a | n/a | n/a |
| Queue<T> | Enqueue, O(1), or O(n) if the queue must be resized | n/a | Dequeue, O(1) | n/a | n/a | n/a |
| HashSet<T> | O(1) or O(n) if the set must be resized | Add O(1) or O(n) | O(1) | n/a | n/a | n/a |
| SortedSet<T> | O(1) or O(n) if the set must be resized | Add O(1) or O(n) | O(1) | n/a | n/a | n/a |
| LinkedList<T> | AddLast O(1) | Add After O(1) | O(1) | n/a | n/a | O(n) |
| Dictionary <TKey, TValue> | O(1) or O(n) | n/a | O(1) | O(1) | n/a | n/a |
| SortedDictionary-<TKey, TValue> | O(log n) | n/a | O(log n) | O(log n) | n/a | n/a |
| SortedList <TKey, TValue> | O(n) for unsorted data, O(log n) for end of list, O(n) if resize is needed | n/a | O(n) | O(log n) to read/write, O(log n) if the key is in the list, O(n) if the key is not in the list | n/a | n/a |