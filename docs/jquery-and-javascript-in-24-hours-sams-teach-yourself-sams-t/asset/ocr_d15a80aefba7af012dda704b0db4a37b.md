This indicates that Node will not exist as a class in itself, but rather that you will instantiate Nodes of Robots and Nodes of Data objects. The actual type you'll pass in is represented by T.

Thus, InternalNode now becomes InternalNode<T> (read that as “InternalNode of T”). And InternalNode<T> points not to a Data object and another Node, rather, it points to a T (whatever type of object) and a Node<T>. You can see this on lines 118-119.

Look carefully at the insert() function defined on lines 107-129. The logic is just the same, but where we used to have a specific type (Data) we now have T. Thus, on line 107 the parameter is a pointer to a T. Later, when we instantiate the specific lists, the T will be replaced by the compiler with the right type (Data or Robot).

The important thing is that the InternalNode can continue working, indifferent to the actual type. It knows to ask the objects to compare themselves. It doesn’t care whether Robot objects compare themselves in the same way Data objects do. In fact, we can rewrite this so that Robot objects don’t keep their age. We can have them keep their birth date and compute their relative age on-the-fly, and the InternalNode won’t care a bit.

# # Using Template Items

You can treat template items as you would any other type. You can pass them as parameters, either by reference or by value, and you can return them as the return values of functions, also by value or by reference.

The TemplateList program in Listing 23.2 demonstrates how to pass Template objects. Compare the following listing with the code in Listing 23.1.

# LISTING 23.2 The Full Text of TemplateList.cpp

```
1: #include <iostream>
2:
3:
4: enum { kIsSmaller, kIsLarger, kIsSame};
5:
6: class Data
7: {
8: public:
9: Data(int newVal):value(newVal) {}
10: ~Data()
11: {
12: std::cout << "Deleting Data object with value: ";
13: std::cout << value << "\n";
14: }
15: int compare(const Data&);
16: void show() { std::cout << value << "\n"; }
17: private:
```