In summary, the default operations of assignment and initialization may be dangerous when objects point to dynamic data on the free store.¹ Member-by-member assignment and initialization cause only pointers to be copied, not the pointed-to data. If a class allocates and deallocates dynamic data, it almost certainly needs the following suite of member functions to ensure deep copying of dynamic data:

```
class SomeClass
{
public:
   .
   .
   .
   SomeClass( . . . );
   // Constructor

   SomeClass(const SomeClass& anotherObject ;
   // Copy constructor, for deep copying in initializations

   ~SomeClass();
   // Destructor, to clean up the free store

private:
   .
   .
   .
};
```

+   14.5.1 If you want to copy all of the pointed-to data in a struct or class, should you use deep or shallow copying? (p. 746)
+   14.5.2 Two of the ways that C++ defines initialization are initialization in a variable declaration and passing an argument by value. What is the third way that C++ defines initialization? (pp. 748–749)
+   14.5.3 Every class that manipulates dynamic data should have a constructor, a destructor, and which other member function? (p. 746)
+   14.5.4 What is a copy constructor? (p. 748)

# 14.6 Sorted Linked List

As we saw in the array-based list implementation, the only operations that differ between an unsorted list and a sorted list are the insert operation and the delete operation. The same is true in the linked implementation.

To insert a component into its proper place in a sorted list, we must loop through the nodes until we find where the component belongs. Because the `SortedList` class keeps components in ascending order, we can recognize where a component belongs by finding the node that contains a value *greater than* the one being inserted. Our new node should be inserted directly before the node with that value; therefore, we must keep track of the

1. In Chapter 16, we will see how operators such as -> can be given new meaning through a mechanism called overloading. Using overloading, it becomes possible to create an * operation for a class that implements deep copying. For example, that is how the `string` class avoids performing a shallow copy when one string is assigned to another.