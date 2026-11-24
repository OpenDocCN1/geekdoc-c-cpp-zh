This chapter introduces C++ language features that can have a powerful impact on how we design and implement software: templates, operator overloading, and exceptions. A template, as the name suggests, is a pattern from which we can create multiple instances of something. You may be wondering, “What’s new about that? Classes let us create multiple instances of objects.” In reality, the C++ template mechanism carries the concept of “instance” to a higher level. It lets us create specialized instances of functions or entire classes without having to explicitly change or extend them.

Operator overloading allows us to redefine the standard C++ operators. In particular, we can redefine the relational operators so that they can be used to compare class objects. Exceptions are unusual events that happen during execution. The C++ exception-handling mechanism allows one part of a program to detect that an exception has occurred and another part of the program to respond to it. The part that does the detection is said to throw an exception, and the part that responds (called an exception handler) is said to catch the exception.

# 16.1 Template Classes

In Chapter 13, we defined a List abstract data type (ADT) that represented a list of unsorted components, each of type ItemType. We coded this ADT as a C++ class named List, and the header file List.h was written as follows (abbreviated here by omitting the function preconditions and postconditions):

```
const int MAX_LENGTH = 100; // Maximum number of components
typedef int ItemType; // Type of each component

class List
{
public:
    List();
    // Action responsibilities
    void Insert(ItemType item);
    void Delete(ItemType item);
    void ResetList();

    ItemType GetNextItem();
    // Knowledge responsibilities
    int LengthIs() const;
    bool IsEmpty() const;
    bool IsFull() const;
    bool IsThere(ItemType item ) const;
    bool HasNext() const;

private:
    int length;
    int currentPos;
    ItemType data[MAX_LENGTH];
};
```

The typedef statement lets us choose a particular type for ItemType, as long as it is a simple type or the string class. (This restriction exists because the List member functions use relational operators to compare list items. ItemType cannot be an array type, for example, because relational operations cannot be applied to an entire array as an aggregate.)