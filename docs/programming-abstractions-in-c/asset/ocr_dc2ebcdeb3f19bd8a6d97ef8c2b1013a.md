Using array syntax to perform map operations is becoming increasingly common in programming languages even beyond the C++ domain. Many popular scripting languages implement all arrays internally as maps, making it possible to use index values that are not necessarily integers. Arrays implemented using maps as their underlying representation are called *associative arrays*.

# 5.5 The set class

One of the most useful collection classes is the **Set** class, which exports the entries shown in Table 5-6. This class is used to model the mathematical abstraction of a *set*, which is a collection in which the elements are unordered and in which each value appears only once. Sets turn out to be extremely useful in many algorithmic

TABLE 5-6 Entries exported by the set .h interface

| Constructor | |
|---|---|
| `Set<type>()` | Creates an empty set containing values of the specified type. |

| Methods | |
|---|---|
| `size()` | Returns the number of elements in the set. |
| `isEmpty()` | Returns `true` if the set is empty. |
| `add(value)` | Adds the value to the set. If the value is already in the set, no error is generated, and the set remains unchanged. |
| `remove(value)` | Removes the value to the set. If the value is not present, no error is generated, and the set remains unchanged. |
| `contains(value)` | Returns `true` if value is in the set. |
| `clear()` | Removes all elements from the set. |
| `isSubsetOf(set)` | Returns `true` if this set is a subset of the set passed as an argument. |
| `first()` | Returns the first element of the set in the ordering specified for its value type. |

| Operators | |
|---|---|
| `s1 + s2` | Returns the *union* of `s1` and `s2`, which consists of the elements in either or both of the original sets. |
| `s1 * s2` | Returns the *intersection* of `s1` and `s2`, which consists of the elements common to both of the original sets. |
| `s1 - s2` | Returns the *set difference* of `s1` and `s2`, which consists of the all elements in `s1` that are not present in `s2`. |
| `s1 += s2` `s1 -= s2` `s1 *= s2` | The `+`, `-`, and `*` operators can be combined with assignment just as they can with numeric values. For `+=` and `-=`, the right hand value can be a set, a single value, or a list of values separated by commas. |