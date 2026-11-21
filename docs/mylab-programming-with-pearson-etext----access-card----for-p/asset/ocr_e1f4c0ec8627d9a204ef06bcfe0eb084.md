# # DISPLAY 18.6 STL Basic Sequential Containers

| Template Class Name | Iterator Type Names | Kind of Iterators | Library Header File |
| :--- | :--- | :--- | :--- |
| slist | slist<T>::iterator<br>slist<T>::const_iterator | mutable forward<br>constant forward | <slist> |
| Warning: slist is not part of the STL. | | | Depends on implementation and may not be available. |
| list | list<T>::iterator<br>list<T>::const_iterator<br>list<T>::reverse_iterator<br>list<T>::const_reverse_iterator | mutable bidirectional<br>constant bidirectional<br>mutable bidirectional<br>constant bidirectional | <list> |
| vector | vector<T>::iterator<br>vector<T>::const_iterator<br>vector<T>::reverse_iterator<br>vector<T>::const_reverse_iterator | mutable random access<br>constant random access<br>mutable random access<br>constant random access | <vector> |
| deque | deque<T>::iterator<br>deque<T>::const_iterator<br>deque<T>::reverse_iterator<br>deque<T>::const_reverse_iterator | mutable random access<br>constant random access<br>mutable random access<br>constant random access | <deque> |

# # DISPLAY 18.7 Some Sequential Container Member Functions (part 1 of 2)

| Member Function (c is a Container Object) | Meaning |
| :--- | :--- |
| c.size() | Returns the number of elements in the container. |
| c.begin() | Returns an iterator located at the first element in the container. |
| c.end() | Returns an iterator located one beyond the last element in the container. |
| c.rbegin() | Returns an iterator located at the last element in the container. Used with reverse_iterator. Not a member of slist. |
| c.rend() | Returns an iterator located one beyond the first element in the container. Used with reverse_iterator. Not a member of slist. |
| c.push_back(Element) | Insert the Element at the end of the sequence. Not a member of slist. |