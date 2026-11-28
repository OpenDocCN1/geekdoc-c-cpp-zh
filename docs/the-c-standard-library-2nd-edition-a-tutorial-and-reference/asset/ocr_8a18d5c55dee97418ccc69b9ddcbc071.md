```
```cpp
T& map::operator[] (const key_type& key)
T& map::operator[] (key_type&& key)
```
```

+   - Operator [] for associative arrays.
+   - Return the corresponding value to key in map.
+   - If no element with a key equal to key exists, these operations create a new element automatically with this key (copied or moved) and a value that is initialized by the default constructor of the value type. Thus, you can't have an invalid index (only wrong behavior). See Section 6.2.4, page 185, and Section 7.8.3, page 344, for details.
+   - With the second form, the state of key is undefined afterward (this form provides move semantics for the case that the key doesn't exist yet).
+   - The first form is equivalent to:
+       `(*(insert(make_pair(key,T()))).first).second`
+   - The second form is available since C++11.
+   - Provided by map, unordered_map.

```
```cpp
reference container::front ()
const_reference container::front () const
```
```

+   - Both return the first element (the element with index 0).
+   - The caller must ensure that the container contains an element (size()>0); otherwise, the behavior is undefined.
+   - For strings, it is provided since C++11.
+   - Provided by array, vector, deque, list, forward list, string.

```
```cpp
reference container::back ()
const_reference container::back () const
```
```

+   - Both return the last element (the element with index size()-1).
+   - The caller must ensure that the container contains an element (size()>0); otherwise, the behavior is undefined.
+   - For strings, it is provided since C++11.
+   - Provided by array, vector, deque, list, string.

```
```cpp
T* container::data ()
const T* container::data () const
```
```

+   - Both return an ordinary C-style array with all elements (that is, a pointer to the first element).
+   - This function is provided to pass the elements of the array to C-style interfaces.
+   - For strings, only the second form is provided.
+   - For arrays and vectors, available since C++11.
+   - Provided by array, vector, string.