```
std::string my_string(cstring1);
or
std::string my_string("Hello world!");
```

The string class provides convenient functionality through its member functions, for example my_string.length() will return the number of characters in my_string. The + operator is overloaded to implement concatenation, so after

```
std::string str1("Very");
std::string str2(" ");
std::string str3("good");
std::string str4 = str1 + str2 + str3;
```

str4 will contain “Very good”. The comparison operator < is overloaded in the appropriate manner to allow sorting (see Section 2.1.5, below) of strings. For further string functionality, see the STL documentation or Lischner (2003).

# 2.1.4 Containers and iterators

Containers serve to store collections of objects and iterators serve to access the elements of a container. The C++ Standard Library implements a number of containers as class templates, allowing the containers to be created for any type, built-in or user-defined, as long as objects of that type can be copied and assigned freely,1 with some containers stipulating additional requirements. The standard containers used in this book are list, map and vector.

Each container has a default constructor, which initialises the container to be empty. A copy constructor initialising a container with a copy of all objects in the original container is also defined. For further containers2 there is a distinction between sequence and associative containers. The former store objects in the order in which they were added to the container, while the latter maintain their contents in ascending order to speed up searching, where the order relation can be specified by the user through an additional argument in the constructor. For our purposes, the default and copy constructors are typically sufficient.

To access elements in a container, there are five categories of iterators: input, output, forward, bidirectional, and random access. Essentially, an iterator is an abstraction of a pointer — in fact, a random access iterator behaves as a C++ pointer. It can be dereferenced with the * operator, and incremented or decremented with the ++ and -- operators (to iterate to the next or previous elements in the container, respectively). It supports the [] to access any index in the sequence relative to the present position of the random access iterator, and the iterator can be moved forward or backward any number of steps by

1 Note that pointers to objects will meet this requirement even in cases where the objects themselves do not.

2 There are also constructors allowing the user to specify an allocator to replace the operators new and delete for managing memory in a container. However, this goes beyond the scope of the present discussion. For details, see e.g. Lischner (2003).