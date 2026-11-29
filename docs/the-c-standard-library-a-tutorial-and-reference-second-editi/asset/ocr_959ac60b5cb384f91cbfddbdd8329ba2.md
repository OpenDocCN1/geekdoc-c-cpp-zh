# 6.11 Container Elements

Elements of containers must meet certain requirements because containers handle them in a special way. In this section, I describe these requirements and discuss the consequences of the fact that containers make copies of their elements internally.

# 6.11.1 Requirements for Container Elements

Containers, iterators, and algorithms of the STL are templates. Thus, they can process both predefined or user-defined types. However, because of the operations that are called, some requirements apply. The elements of STL containers must meet the following three fundamental requirements:

+   1. An element must be copyable or movable. Thus, an element type implicitly or explicitly has to provide a copy or move constructor.
+   
+      A generated copy should be equivalent to the source. This means that any test for equality returns that both are equal and that both source and copy behave the same.
+   
+   2. An element must be (move) assignable by the assignment operator. Containers and algorithms use assignment operators to overwrite old elements with new elements.
+   
+   3. An element must be destroyable by a destructor. Containers destroy their internal copies of elements when these elements are removed from the container. Thus, the destructor must not be private. Also, as usual in C++, a destructor must not throw; otherwise, all bets are off.

These three operations are generated implicitly for any class. Thus, a class meets the requirements automatically, provided that no special versions of these operations are defined and no special members disable the sanity of those operations.

Elements might also have to meet the following requirements:

+   - For some member functions of sequence containers, the default constructor must be available. For example, it is possible to create a nonempty container or increase the number of elements with no hint of the values those new elements should have. These elements are created without any arguments by calling the default constructor of their type.
+   
+   - For several operations, the test of equality with operator == must be defined and is especially needed when elements are searched. For unordered containers, however, you can provide your own definition of equality if the elements do not support operator == (see Section 7.9.7, page 379).
+   
+   - For associative containers, the operations of the sorting criterion must be provided by the elements. By default, this is the operator <, which is called by the less<> function object.
+   
+   - For unordered containers, a hash function and an equivalence criterion must be provided for the elements. See Section 7.9.2, page 363, for details.