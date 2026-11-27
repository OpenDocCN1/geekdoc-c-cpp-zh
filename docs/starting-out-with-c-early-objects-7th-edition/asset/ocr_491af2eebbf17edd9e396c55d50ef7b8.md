| Member Function | Description |
| :--- | :--- |
| `at(position)` | Returns the value of the element located at position in the vector. Example: `x = myvector.at(5);` This returns and assigns the value of the element in position 5 of 'myvector' to x. |
| `back()` | Returns a reference to the last element in the vector. Example: `cout << myvector.back() << endl;` |
| `begin()` | Returns an iterator pointing to the vector's first element. Example: `it = myvector.begin();` |
| `capacity()` | Returns the maximum number of elements that may be stored in the vector without requiring more storage to be allocated. (This is not the same value as returned by the size member function). Example: `cout << myvector.capacity();` |
| `clear()` | This statement assigns the capacity of 'myvector' to n. Clears a vector of all its elements. Example: `myvector.clear();` |
| `empty()` | This statement removes all the elements from 'myvector'. Returns true if the vector is empty. Otherwise, it returns false. Example: `if (myvector.empty()) cout << "This vector is empty.";` |
| `end()` | Returns an iterator pointing to the last element of the vector. Example: `it = myvector.end();` |
| `erase(iterator)` | Clears the vector element pointed to by the iterator 'iter' to be removed. Example: `myvector.erase(iter)` |
| `erase(iterator1, iterator2)` | Removes all vector elements in the range specified by the iterators 'iter1' and 'iter2'. Example: `myvector.erase(iter1, iter2)` |
| `front()` | Returns a reference to the vector's first element. Example: `cout << myvector.front() << endl;` |