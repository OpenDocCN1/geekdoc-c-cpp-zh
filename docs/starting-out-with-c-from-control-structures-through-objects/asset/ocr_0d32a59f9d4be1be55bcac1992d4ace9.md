# Table 16-6 (continued)

| Member Function | Examples and Description |
| :--- | :--- |
| `clear()` | Clears a vector of all its elements. Example: `vect.clear();` This statement removes all the elements from `vect`. |
| `empty()` | Returns true if the vector is empty. Otherwise, it returns false. Example: `if (vect.empty()) cout << "The vector is empty.";` This statement displays the message if `vect` is empty. |
| `end()` | Returns an iterator pointing to the vector's last element. Example: `iter = vect.end();` |
| `erase()` | Causes the vector element pointed to by the iterator `iter` to be removed. Example: `vect.erase(iter);` |
| `erase(iter1, iter2)` | Causes all the vector elements from the iterator `iter1` to the iterator `iter2` to be removed. Example: `vect.erase(firstIter, secondIter);` |
| `front()` | Returns a reference to the vector's first element. Example: `cout << vect.front() << endl;` |
| `insert(iter, value)` | Inserts a value into a vector. Example: `vect.insert(iter, 22);` This statement inserts the value 22 into `vect`. The value is inserted into the element before the one pointed to by `iter`. |
| `resize(n, value)` | Resizes a vector by `n` new elements. The elements are initialized with `value`. Example: `vect.resize(10, 0);` This statement adds ten new elements to `vect` and initializes the new elements with the value 0. |
| `reverse()` | Reverses the order of the items stored in a vector. Example: `vect.reverse();` |

# Algorithms

There are many algorithms in the STL, implemented as function templates. Program 16-15 demonstrates random_shuffle, sort, and binary_search.