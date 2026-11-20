Using a smart pointer works in the same way as an ordinary pointer:

```
std::cout << "Box volume = " << pBox->volume() << std::endl;
```

A smart pointer that you define with a base class type, can store a pointer to a derived class type. For example, given the CBox and CCandyBox classes that you saw in Chapter 9, you could define a shared_ptr like this:

```
shared_ptr<CBox> pBox { new CCandyBox {2,2,2} };
```

pBox points to a CCandyBox object so smart pointers work in the same way as ordinary pointers in this respect too.

If you use a local smart pointer in a function to point to an object on the heap, the memory for the object will be automatically released when the function returns — assuming that you are not returning the smart pointer from the function. You can use smart pointers as class members. If you are defining a class that uses smart pointers to keep track of heap objects, you won't need to implement a destructor to be sure that the memory for the objects is released when the class object is destroyed. The default constructor will call the destructor for each member that is a smart pointer.

# Accessing the Raw Pointer in a Smart Pointer

You will sometimes need access to the address that a smart pointer contains; this is called a raw pointer. You will see later in the book that there are circumstances with the MFC where you need a raw pointer because MFC member functions do not accept smart pointers as arguments. Calling the get() member for a smart pointer object returns the raw pointer, which you can then pass to a function that requires it.

Calling the reset() member of a smart pointer resets the raw pointer to nullptr. This will cause the object that is pointed to be destroyed when there are no other smart pointers that contain the same address.

# Casting Smart Pointers

You cannot use the standard cast operators such as static_cast, dynamic_cast, and const_cast with smart pointers. When you need to cast a smart pointer, you must use static_pointer_cast, dynamic_pointer_cast, and const_pointer_cast instead of the standard operators. When you use dynamic_pointer_cast to cast a shared_ptr<T> object to a shared_ptr<Base> object, the result will be a shared_ptr containing nullptr if base is not a base class for T. The cast operations for smart pointers are defined as function templates in the memory header.

# ALGORITHMS

Algorithms are STL function templates that operate on a set of objects that are made available to them by an iterator. Because the objects are accessed through an iterator, an algorithm needs no knowledge of the source of the objects. The objects could be retrieved by the iterator from a container or even from a stream. Because iterators work like pointers, all STL functions that accept an iterator as an argument will work equally well with a regular pointer.

As you'll see, you will frequently use containers, iterators, and algorithms in concert, in the manner illustrated in Figure 10-1.