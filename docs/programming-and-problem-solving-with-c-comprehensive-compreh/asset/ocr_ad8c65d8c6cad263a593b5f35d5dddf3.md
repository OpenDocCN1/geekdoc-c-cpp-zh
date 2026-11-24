```
class SomeClass
{
public:
.
.
.
SomeClass( ... );
// Constructor
of dynamic data: SomeClass(const SomeClass& anotherobject ;
// Copy-constructor, for deep copying in initializations
~SomeClass();
// Destructor, to clean up the free store
private:
.
.
.
};
```

# QUICK CHECK

![](bbox=[0.47, 0.47, 0.52, 0.51])

14.5.1 If you want to copy all of the pointed-to data in a struct or class, should you use deep or shallow copying? (p. 746) 14.5.2 Two of the ways that C++ defines initialization are initialization in a variable declaration and passing an argument by value. What is the third way that C++ defines initialization? (pp. 748–749) 14.5.3 Every class that manipulates dynamic data should have a constructor, a destructor, and which other member function? (p. 746) 14.5.4 What is a copy constructor? (p. 748)

# 14.6 Sorted Linked List

As we saw in the array-based list implementation, the only operations that differ between an unsorted list and a sorted list are the insert operation and the delete operation. The same is true in the linked implementation.