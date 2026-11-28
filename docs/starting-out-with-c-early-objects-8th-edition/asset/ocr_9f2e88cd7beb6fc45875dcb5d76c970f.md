# Table 16-4 Selected Member Functions of the Vector Class (continued)

| Member Function | Description |
|---|---|
| `insert(iter, n, value)` | Inserts n copies of value into the vector, starting just before the position pointed to by the iterator `iter`.
Example:
`vect.insert(iter, 7, x);`
This statement inserts 7 copies of the value x just before the element pointed to by the iterator `iter`. |
| `pop_back()` | Removes the last element from the vector.
Example:
`vect.pop_back();`
This statement removes the last element of `vect`, thus reducing its size by one. |
| `push_back(value)` | Stores `value` as the new last element of the vector. If the vector is already filled to capacity, it is automatically resized.
Example:
`vect.push_back(7);`
This statement stores 7 as the new last element of `vect`. |
| `reverse()` | Reverses the order of the elements in the vector (the last element becomes the first element, and the first element becomes the last element.)
Example:
`vect.reverse();.` |
| `resize(n)`<br>`resize(n, value)` | Resizes a vector to have n elements, where n is greater than the vector's current size. If the optional `value` argument is included, each of the new elements will be initialized with that value.
Example where `vect` currently has 4 elements:
`vect.resize(6, 99);`
adds two elements to the end of the vector, each initialized to 99. |
| `size()` | Returns the number of elements in the `vector`.
Example:
`cout << vector.size() << endl;` |
| `swap(vector2)` | Swaps the contents of the vector with the contents of `vector2`.
Example:
`vect1.swap(vect2);`
The statement above swaps the contents of `vect1` and `vect2`. |

# Algorithms

The algorithms provided by the STL are implemented as function templates and perform various operations on elements of containers. There are many algorithms in the STL; Table 16-5 lists a few of them. (The table gives only general descriptions.)