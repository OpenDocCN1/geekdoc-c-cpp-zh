# # WHAT YOU LEARNED IN THIS CHAPTER

| TOPIC | CONCEPT |
| :--- | :--- |
| Standard Template Library | The STL includes templates for containers, iterators, algorithms, and function objects. |
| Containers | A container is a class object for storing and organizing other objects. Sequence containers store objects in a sequence, like an array. Associative containers store elements that are key/object pairs, where the key determines where the pair is stored in the container. |
| Iterators | Iterators are objects that behave like pointers. Iterators are used in pairs to define a set of objects by a semi-open interval, where the first iterator points to the first object in the series, and the second iterator points to a position one past the last object in the series. |
| Stream iterators | Stream iterators are iterators that allow you to access or modify the contents of a stream. |
| Iterator categories | There are four categories of iterators: input and output iterators, forward iterators, bidirectional iterators, and random access iterators. Each successive category of iterator provides more functionality than the previous one; thus, input and output iterators provide the least functionality, and random access iterators provide the most. |
| Smart pointers | Smart pointers are objects of template class types that encapsulate raw pointers. By using smart pointers instead of raw pointers you can often avoid the need to worry about deleting objects that you have allocated on the heap and thus avoid the risk of memory leaks. |
| Algorithms | Algorithms are template functions that operate on a sequence of objects specified by a pair of iterators. |
| Function objects | Function objects are objects of a type that overloads the () operator (by implementing operator() in the class). The STL defines a wide range of standard function objects for use with containers and algorithms; you can also write your own classes to define function objects. |
| Lambda expressions | A lambda expression defines an anonymous function object without the need to explicitly define a class type. You can use a lambda expression as an argument to STL algorithms that expect a function object as an argument. |
| Stateless lambda expressions | A stateless lambda expression does not refer to any variables in an enclosing scope. You can store a pointer to a stateless lambda expression in a function pointer. |
| Polymorphic function wrappers | A polymorphic function wrapper is an instance of the function<> template that you can use to wrap a function object. You can also use a polymorphic function wrapper to wrap a lambda expression. |