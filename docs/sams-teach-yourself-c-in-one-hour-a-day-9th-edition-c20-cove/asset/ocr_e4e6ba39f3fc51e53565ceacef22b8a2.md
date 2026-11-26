| DO | DON'T |
|---|---|
| DO use smart pointer classes to manage memory and resources. | DON'T use deprecated smart pointers such as the `std::auto_ptr`. Use `std::unique_ptr` instead. |

# ## Summary

In this lesson, you learned the basics of smart pointers. You saw how using the right smart pointers can help reduce allocation and object ownership-related problems. You also explored the different smart pointer types and learned that it is important to know the behavior of a smart pointer class before adopting it in an application. You now know that you should not use `std::auto_ptr` as it invalidates the source during a copy or an assignment. You also learned about smart pointer classes such as `std::unique_ptr`.

# ## Q&A

Q. I need a vector of pointers. Should I choose `auto_ptr` as the object type to be held in the vector?

A. As a rule, you should never use `std::auto_ptr`. It has been deprecated. A single copy or assignment operation can render the source object unusable.

Q. What two operators does a class always need to load in order to be called a smart pointer class?

A. A class always need to load the operators `*` and `->`. They help use objects of the class with regular pointer semantics.

Q. I have an application in which `Class1` and `Class2` each hold member attributes that point to objects of the other's type. Should I use a reference-counted pointer in this scenario?

A. You probably shouldn't do this because of the cyclic dependency that will keep the reference count from going down to zero and that will consequently keep objects of the two classes permanently in the heap.

Q. A string class dynamically manages character arrays on the free store. Is a string class therefore a smart pointer, too?

A. No, it isn't. A string class typically doesn't implement the operators `*` and `->` and therefore cannot be classified as a smart pointer.