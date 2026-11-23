# Unordered Associative Container Method Requirements

The standard prescribes quite a few additional method requirements for unordered associative containers, as listed in the following table. In the last column, n is the number of elements in the container.

| METHOD | DESCRIPTION | COMPLEXITY |
| :--- | :--- | :--- |
| Constructor taking an iterator range | Constructs the container and inserts the elements from the iterator range. The iterator range need not refer to another container of the same type. Note that all constructors of unordered associative containers must take an equality predicate. The constructors should provide a default constructed object as the default value. | On average O(n), worst case O(n²) |
| Constructor taking an initializer_list<value_type> as parameter | Constructs the container and inserts the elements from the initializer list into the container. | On average O(n), worst case O(n²) |
| Assignment operator with an initializer_list<value_type> as right-hand side | Replaces all elements from the container with the elements from the initializer list. | On average O(n), worst case O(n²) |
| hasher hash_function() const; | Returns the hash function. | Constant |
| key_equal key_eq() const; | Returns the equality predicate for comparing keys. | Constant |
| pair<iterator, bool> insert(value_type&&); insert(iterator const_iterator hint, value_type&&); | Two different forms of insert. The hint can be ignored by the implementation. Containers that allow duplicate keys return just iterator for the first form, because insert() always succeeds in that case. | On average O(1), worst case O(n) |
| void insert(InputIterator start, InputIterator end); | Inserts a range of elements. The range need not be from a container of the same type. | On average O(m) with m the number of elements to insert. Worst case O(m²+n*m) |