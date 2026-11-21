+   d) Built-in arrays, bitsets and valarrays are all _____ containers.
+   e) A(n) _____ constructor (new in C++11) moves the contents of an existing container of the same type into a new container, without the overhead of copying each element of the argument container.
+   f) The _____ container member function returns the number of elements currently in the container.
+   g) The _____ container member function returns true if the contents of the first container are not equal to the contents of the second, otherwise, returns false.
+   h) We use iterators with sequences—these can be input sequences or output sequences, or they can be _____.
+   i) The Standard Library algorithms operate on container elements only indirectly through Applications with frequent insertions and deletions in the middle and/or at the extremes of a container normally use a(n) _____.
+   j) Function _____ is available in every first-class container (except forward_list) and it returns the number of elements currently stored in the container.
+   k) It can be wasteful to double a vector's size when more space is needed. For example, a
+   l) full vector of 1,000,000 elements resizes to accommodate 2,000,000 elements when a new element is added, leaving 999,999 unused elements. You can use _____ and _____ to control space usage better.
+   m) As of C++11, you can ask a vector or deque to return unneeded memory to the system by calling member function _____.
+   n) The associative containers provide direct access to store and retrieve elements via keys (often called search keys). The ordered associative containers are multiset, set, _____ and _____.
+   o) Classes _____ and _____ provide operations for manipulating sets of values where the values are the keys—there is not a separate value associated with each key.
+   p) We use C++11's auto keyword to _____.
+   q) A multimap is implemented to efficiently locate all values paired with a given _____.
+   r) The Standard Library container adapters are stack, queue and _____.

# Discussion Questions

+   15.6 Explain why using the “weakest iterator” that yields acceptable performance helps produce maximally reusable components.
+   15.7 Why is it expensive to insert (or delete) an element in the middle of a vector?
+   15.8 Containers that support random-access iterators can be used with most but not all Standard Library algorithms. What is the exception?
+   15.9 Why would you use operator * to dereference an iterator?
+   15.10 Why is insertion at the back of a vector efficient?
+   15.11 When would you use a deque in preference to a vector?
+   15.12 Describe what happens when you try to insert an element in a vector whose memory is exhausted.
+   15.13 When would you prefer a list to a deque?
+   15.14 What happens when the map subscript is a key that’s not in the map?
+   15.15 Use C++11 list initializers to initialize the vector names with the strings “Suzanne”, “James”, “Maria” and “Juan”. Show both common syntaxes.