```
{
    return myNums[index];
}
```

By using const, you protect the internal member MyBuffer::myNums against direct modification from the outside via operator[]. In addition to classifying the return value as const, you restrict the operator function type to const to ensure that it cannot modify the class's member attributes.

In general, use the maximum possible const restriction to avoid unintentional data modifications and increase protection of the class's member attributes.

You can improve on the version shown in Listing 12.10 by implementing a const version of the subscription operator :

```
const int& operator[] (unsigned int index) const
{
    return myNums[index];
}
```

This amendment is required to support const instances of the MyBuffer class, such as this:

```
const MyBuffer constBuf(20);
cout << constBuf[0];
```

There are other binary operators (refer to Table 12.2) that can be redefined or overloaded but that are not discussed further in this lesson. Their implementation, however, is similar to the implementations of those that have already been discussed.

Other operators, such as the logical operators and the bitwise operators, need to be programmed if the purpose of a class would be enhanced by having them. Clearly, a calendar class such as date does not necessarily need to implement logical operators, whereas a class that performs numeric functions might need them.

Keep the objective of your class and its use in perspective when overloading operators or writing new ones.

# The Function Operator ( )

The operator (), which makes objects behave like functions, is called a function operator. Such operators are used in the Standard Template Library (STL), especially with STL algorithms. They can be used to make decisions; such function objects are typically called unary or binary predicates, depending on the number of operands they work on. Listing 12.11 shows a really simple function object to help you understand what gives these objects such an intriguing name.