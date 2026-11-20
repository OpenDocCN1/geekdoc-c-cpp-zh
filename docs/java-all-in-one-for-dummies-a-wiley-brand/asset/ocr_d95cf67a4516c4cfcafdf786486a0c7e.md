| Constructor | Explanation |
| :--- | :--- |
| remove(Object elem) | Removes an object from the list. Note that if more than one element refers to the object, this method removes only one of them. It returns a boolean that indicates whether the object was in the list. |
| removeAll(Collection c) | Removes all the objects in the specified collection from this linked list. |
| removeFirst() | Retrieves the first element and removes it from the list. It returns the element that was retrieved. If the list is empty, it throws NoSuchElementException. |
| removeFirstOccurrence(Object elem) | Finds the first occurrence of elem in the list and removes this occurrence from the list. It returns false if the list has no such occurrence. |
| removeLast() | Retrieves the last element and removes it from the list. It returns the element that was retrieved. If the list is empty, it throws NoSuchElementException. |
| removeLastOccurrence(Object elem) | Finds the last occurrence of elem in the list and removes this occurrence from the list. It returns false if the list has no such occurrence. |
| retainAll(Collection c) | Removes all the objects that are not in the specified collection from this linked list. |
| set(int index, Object elem) | Sets the specified element to the specified object. The element that was previously at that position is returned as the method's return value. |
| size() | Returns the number of elements in the list. |
| toArray() | Returns the elements of the linked list as an array of elements (Object[]). |
| toArray(type[] array) | Returns the elements of the linked list as an array whose type is the same as the array passed via the parameter. |

As you look over these methods, you'll find several that seem to do the same thing. These similar methods usually have subtle differences. The getFirst and peek methods, for example, both return the first element from the list without removing the element. The only difference is what happens if the list is empty. In that case, getFirst throws an exception, but peek returns null.