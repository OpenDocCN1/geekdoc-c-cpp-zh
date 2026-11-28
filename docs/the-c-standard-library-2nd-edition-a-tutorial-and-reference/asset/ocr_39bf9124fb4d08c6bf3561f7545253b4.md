+   - Insert value into an associative or unordered container.
+   - The first and third forms copy value.
+   - The second and fourth forms move value to the container so that the value of value is unspecified afterward.
+   - Containers that allow duplicates, (unordered) multisets and multimaps, have the first and second signatures. They return the position of the new element. Since C++11, newly inserted elements are guaranteed to be placed at the end of existing equivalent values.
+   - Containers that do not allow duplicates, (unordered) sets and maps, have the second and fourth signature. If they can't insert the value because an element with an equal value or key exists, they return the position of the existing element and false. If they can insert the value, they return the position of the new element and true.
+   - T is the type of the container elements. Thus, for (unordered) maps and multimaps, it is a key/value pair.
+   - For map, multimap, unordered map, and unordered multimap, the corresponding form with move semantic is a member template (see Section 3.2, page 34). Thus, value may have any type convertible into the value type (key/value pair) of the container. This was introduced to allow you to pass two strings so that the first one gets converted into a constant string (which is the key type).
+   - The functions either succeed or have no effect, provided that for unordered containers the hash function does not throw.
+   - For all containers, references to existing elements remain valid. For associative containers, all iterators to existing elements remain valid. For unordered containers, iterators to existing elements remain valid if no rehashing is forced (if the number of resulting elements is equal to or greater than the bucket count times the maximum load factor).
+   - The second and fourth forms are available since C++11.
+   - Provided by set, multiset, map, multimap, unordered set, unordered multiset, unordered map, unordered multimap.

```
iterator container::emplace (args)
pair<iterator,bool> container::emplace (args)
```

+   - Insert a new element initialized by args into an associative or unordered container.
+   - Containers that allow duplicates (ordered and unordered multisets and multimaps) have the first signature. They return the position of the new element. It is guaranteed that newly inserted elements are placed at the end of existing equivalent values.
+   - Containers that do not allow duplicates (ordered and unordered sets and maps) have the second signature. If they can't insert the value because an element with an equal value or key exists, they return the position of the existing element and false. If they can insert the value, they return the position of the new element and true.
+   - The function either succeeds or has no effect, provided that for unordered containers the hash function does not throw.