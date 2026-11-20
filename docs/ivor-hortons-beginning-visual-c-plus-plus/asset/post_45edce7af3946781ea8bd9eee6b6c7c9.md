
| TOPIC | CONCEPT |
| :--- | :--- |
| Derived interface classes | An interface class can be derived from another interface class, and the derived interface contains the members of both interfaces. |
| Delegates | A delegate is an object that encapsulates one or more pointers to functions that have the same return type and parameter list. Invoking a delegate calls all the functions pointed to by the delegate. |
| Event members of a class | An event member of a class can signal when the event occurs by calling one or more handler functions that have been registered with the event. |
| Generic C++/CLI classes | A generic class is a parameterized type that is instantiated at runtime. The arguments you supply for type parameters when you instantiate a generic type can be value class types or reference class types. |
| Collection classes | The System::Collections::Generic namespace contains generic collection classes that define type_safe collections of objects of any C++/CLI type. |
| C++/CLI class libraries | You can create a C++/CLI class library in a separate assembly, and the class library resides in a .dll file. |

## The Standard Template Library

### WHAT YOU WILL LEARN IN THIS CHAPTER:

- The capabilities offered by the STL
- How to create and use containers
- How to use iterators with containers
- The types of algorithms that are available with the STL, and how you can apply the more common ones
- How to use function objects with the STL
- How to define lambda expressions and use them with the STL
- How to use polymorphic function wrappers with lambda expressions
- How to use the STL version that supports C++/CLI class types

As its name implies, the Standard Template Library (STL) is a library of standard class and function templates. You can use these templates to create a wide range of powerful general-purpose classes for organizing your data, as well as functions for processing that data in various ways. The STL is defined by the standard for native C++ and is therefore always available with a conforming compiler. Because of its broad applicability, the STL can greatly simplify programming in many of your C++ applications.

Of course, the STL for native C++ does not work with C++/CLI class types, but in Visual C++ 2010 you have an additional version of the STL available that contains templates and generic functions that you can instantiate with C++/CLI class types.

### WHAT IS THE STANDARD TEMPLATE LIBRARY?

The STL is a large collection of class and function templates that is provided with your native C++ compiler. I'll first explain, in general terms, the kinds of resources the STL provides and how they interact with one another, before diving into the details of working examples. The STL contains six kinds of components: containers, container adapters, iterators, algorithms, function objects, and function adapters. Because they are part of the standard library, the names of the STL components are all defined within the std namespace.

The STL is a very large library, some of which is highly specialized, and to cover the contents fully would require a book in its own right. In this chapter, I'll introduce the fundamentals of how you use the STL and describe the more commonly used capabilities. Before getting into containers in depth, I'll introduce you to the primary components, concepts, and terminology you will find in the STL.

### Containers

Containers are objects that you use to store and organize other objects. A class that implements a linked list is an example of a container. You create a container class from an STL template by supplying the type of the object that you intend to store. For example, vector<T> is a template for a container that is a linear array that automatically increases in size when necessary. T is the type parameter that specifies the type of objects to be stored. Here are a couple of statements that are examples of creating vector<T> containers:

```
vector<string> strings; // Stores object of type string
vector<double> data; // Stores values of type double
```

I chose the vector container as an example because it is probably used most often. The first statement creates the container class, strings, that stores objects of type string, while the second statement creates the data container that stores values of type double.

You can store items of a fundamental type, or of any class type, in a container. If your type argument for an STL container template is a class type, the container can store objects of that type, or objects of any derived class type. Typically, containers store copies of the objects that you store in them, and they automatically allocate and manage the memory that the objects occupy. When a container object is destroyed, the container takes care of deleting the objects it contains and freeing the memory they occupied. One advantage of using STL containers to store your objects is that it relieves you of the chore of managing the memory for them.

The templates for the STL container classes are defined in the standard headers shown in the following table.

| HEADER FILE | CONTENTS |
|---|---|
| vector | A vector<T> container represents an array that can increase in capacity automatically when required. You can only add new elements efficiently to the end of a vector container. Adding elements to the middle of a vector can involve a lot of overhead. |
| deque | A deque<T> container implements a double-ended queue. This is equivalent to a vector but with the additional capability for you to efficiently add elements to the beginning. |
| list | A list<T> container is a doubly-linked list. |
| map | A map<K, T> is an associative container that stores each object (of type T) with an associated key (of type K) that determines where the key/object pair is located. The value of each key in a map must be unique.
This header also defines the multimap<K, T> container where the keys in the key/object pairs do not need to be unique. |
| set | A set<T> container is a map where each object serves as its own key. All objects in a set must be unique. A consequence of using an object as its own key is that you cannot change an object in a set; to change an object you must delete it and then insert the modified version.
This header also defines the multiset<T> container, which is like a set container except that the entries do not need to be unique. |
| bitset | Defines the bitset<T> class template that represents a fixed number of bits.
This is typically used to store flags that represent a set of states or conditions. |

The containers in this table represent the complete set that is available with the STL. All the template names are defined within the std namespace. T is the template type parameter for the type of elements stored in a container; where keys are used, K is the type of key.

Microsoft Visual C++ also includes the headers hash_map and hash_set that define templates for the hash_map<K, T> and hash_set<K, T> containers. These are variations on the map<K, T> and set<K, T> containers. The standard map and set containers use an ordering mechanism to locate entries whereas the hash_map and hash_set containers use a hashing mechanism.

### Container Adapters

The STL also defines container adapters. A container adapter is a template class that wraps an existing STL container class to provide a different, and typically more restricted, capability. The container adapters are defined in the headers in the following table.

| HEADER FILE | CONTENTS |
| :--- | :--- |
| queue | A queue<T> container is defined by an adapter from a deque<T> container by default, but you could define it using a list<T> container. You can only access the first and last elements in a queue, and you can only add elements at the back and remove them from the front. Thus, a queue<T> container works more or less like the queue in your local coffee shop.
This header also defines a priority_queue<T> container, which is a queue that orders the elements it contains so that the largest element is always at the front. Only the element at the front can be accessed or removed. A priority queue is defined by an adapter from a vector<T> by default, but you could use a deque<T> as the base container. |
