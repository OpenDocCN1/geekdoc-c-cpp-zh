look up, or retrieve, the telephone number. The STL provides four associative containers, as shown in Table 16-2.

# Table 16-2 STL Associative Containers

| Container Name | Description |
| :--- | :--- |
| set | Stores a set of keys. No duplicate values are allowed. |
| multiset | Stores a set of keys. Duplicates are allowed. |
| map | Maps a set of keys to data elements. Each key is associated with a unique data element, and duplicate keys are not permitted. |
| multimap | Maps a set of keys to data elements. The same key may be associated with multiple values. |

A map is a container that requires each value stored to be associated with a key. Each key is associated with only one value. The same key may be used, no other value with the same key can be added to the map. A multimap is like a map, except a key may be associated with multiple values.

A set is like a map in which only keys are stored, with no associated values. No item may be stored twice in a set; that is, duplicates are not permitted. A multi set is like a set in which duplicates are permitted.

# Iterators

![](bbox=[0.05, 0.64, 0.15, 0.72])

Iterators are objects that behave like pointers. They are used to access items stored in containers. A typical iterator is an object of a class declared inside a container class. The iterator overloads pointer operators such as * and ->, allowing the iterator to be used in the same manner as the dereferencing operator * in order to provide pointer-like behavior.

Each STL container object provides member