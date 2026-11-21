# # DISPLAY 18.13 map Template Class

# ## map Template Class Details

Type name map<KeyType, T, T2 or map<KeyType, T, Ordering> for a map that associates ("maps") elements of type KeyType to elements of type T. The Ordering is used to sort elements by key value for efficient storage. If no Ordering is given, the ordering used is the binary operator <.

Library header: <map> places the definition in the std namespace.

Defined types include: key_type for the type of the keys, mapped_type for the type of the values mapped to, and size_type. (So, the defined key type key_type is simply what we called KeyType earlier.)

Iterators: iterator, const_iterator, reverse_iterator, and const_reverse_iterator. All iterators are bidirectional. Those iterators not including const_ are neither constant nor mutable, but something in between. For example, if p is of type iterator, then you can change the key value but not the value of type T. Perhaps it is best, at least at first, to treat all iterators as if they were constant. begin(), end(), rbegin(), and rend() have the expected behavior. Adding or deleting elements does not affect iterators, except for an iterator located at the element removed.

# ## Sample Member Functions

| Member Function (m is a Map Object) | Meaning |
|---|---|
| m.insert(Element) | Inserts Element in the map. Element is of type pair<KeyType, T>. Returns a value of type pair<iterator, bool>. If the insertion is successful, the second part of the returned pair is true and the iterator is located at the inserted element. |
| m.erase(Target_Key) | Removes the element with the key Target_Key. |
| m.find(Target_Key) | Returns an iterator located at the element with key value Target_Key. Returns m.end() if there is no such element. |
| m[Target_Key] | Returns a reference to the object associated with the key Target_Key. If the map does not already contain such an object, then a default object of type T is inserted and returned. |
| m.size() | Returns the number of pairs in the map. |
| m.empty() | Returns true if the map is empty; otherwise returns false. |
| m1 == m2 | Returns true if the maps contains the same pairs; otherwise returns false. |

The map template class also has a default constructor, a copy constructor, as well as other specialized constructors not mentioned here. It also has a destructor that returns all storage for recycling and a well-behaved assignment operator.