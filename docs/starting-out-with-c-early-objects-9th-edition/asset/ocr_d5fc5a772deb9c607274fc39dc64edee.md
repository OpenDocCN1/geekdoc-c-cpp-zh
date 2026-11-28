# Summary of Vector Member Functions

Table 8-3 provides a summary of the vector member functions we have discussed, as well as some additional ones.

# Table 8-3 Vector Member Functions

| Member Function | Description |
|---|---|
| `at(position)` | Returns the value of the element located at *position* in the vector.
Example:
`x = vect.at(5); // Assigns the value of vect[5] to x.` |
| `capacity()` | Returns the maximum number of elements that may be stored in the vector without additional memory being allocated. (This is not the same value as returned by the size member function.)
Example:
`x = vect.capacity(); // Assigns the capacity of vect to x.` |
| `clear()` | Clears a vector of all its elements.
Example:
`vect.clear(); // Removes all the elements from vect.` |
| `empty()` | Returns true if the vector is empty. Otherwise, it returns false.
Example:
`if (vect.empty()); // If the vector is empty
 cout << "The vector is empty."; // the message is displayed.` |
| `pop_back()` | Removes the last element from the vector.
Example:
`vect.pop_back(); // Removes the last element of vect, thus
 // reducing its size by 1.` |
| `push_back(value)` | Stores a value in the last element of the vector. If the vector is full or empty, a new element is created.
Example:
`vect.push_back(7); // Stores 7 in the last element of vect.` |
| `reverse()` | Reverses the order of the elements in the vector (the last element becomes the first element, and the first element becomes the last element).
Example:
`vect.reverse(); // Reverses the order of the element in vect.` |
| `resize(n)`<br>`resize(n, value)` | Resizes a vector to have n elements, where n is greater than the vector's current size. If the optional value argument is included, each of the new elements will be initialized with that value.
Example where vect currently has four elements:
`vect.resize(6,99); // Adds two elements to the end of the vector,
 // each initialized to 99.` |
| `size()` | Returns the number of elements in the vector.
Example:
`numElements = vect.size();` |
| `swap(vector2)` | Swaps the contents of the vector with the contents of *vector2*.
Example:
`vect1.swap(vect2); // Swaps the contents of vect1 and vect2.` |