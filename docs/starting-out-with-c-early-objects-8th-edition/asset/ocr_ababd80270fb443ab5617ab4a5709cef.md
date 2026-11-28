Table 17-1 describes some of the list member functions.

# Table 17-1 Selected List Member Functions

| Member Function | Examples and Description |
| :--- | :--- |
| back | `cout << list.back() << endl;`<br>The back member function returns a reference to the last element in the list. |
| erase | `list.erase(iter);`<br>`list.erase(firstIter, lastIter)`<br>The first form causes the list element pointed to by the iterator iter to be removed. The second form causes all of the list elements from firstIter to lastIter to be removed. |
| empty | `if (list.empty())`<br>The empty member function returns true if the list is empty. It returns false if the list has elements. |
| end | `iter = list.end();`<br>end returns an iterator to the end of the list. |
| front | `cout << list.front() << endl;`<br>front returns a reference to the first element of the list. |
| insert | `list.insert(iter, x)`<br>The insert member function inserts an element into the list. The example inserts an element with the value x, just before the element pointed to by iter. |
| merge | `list1.merge(list2);`<br>The merge member function expects both list1 and list2 to be already sorted.<br>Every element of list2 will be inserted into list1 in such a way that the expanded list1 remains sorted. |
| pop_back | `list.pop_back();`<br>pop_back removes the last element of the list. |
| pop_front | `list.pop_front();`<br>pop_front removes the first element of the list. |
| push_back | `list.push_back(x);`<br>push_back inserts an element with value x at the end of the list. |
| push_front | `list.push_front(x);`<br>push_front inserts an element with value x at the beginning of the list. |
| reverse | `list.reverse();`<br>reverse reverses the order in which the elements appear in the list. |
| size() | Returns the number of elements in the list. |
| swap | `list1.swap(list2)`<br>The swap member function swaps the elements stored in two lists. For example, assuming list1 and list2 are lists, the statement shown will exchange the values in the two lists. |
| unique | `list.unique();`<br>unique eliminates duplicate values by removing any element that has the same value as the element before it. |