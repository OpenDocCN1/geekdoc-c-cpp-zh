The StackOfIntegers class is implemented in Listing 10.16.

# LISTING 10.16 StackOfIntegers.cpp

```
#include "StackOfIntegers.h"

StackOfIntegers::StackOfIntegers()
{
    size = 0;
}

bool StackOfIntegers::isEmpty() const
{
    return size == 0;
}

int StackOfIntegers::peek() const
{
    return elements[size - 1];
}

void StackOfIntegers::push(int value)
{
    elements[size++] = value;
}

int StackOfIntegers::pop()
{
    return elements[--size];
}

int StackOfIntegers::getSize() const
{
    return size;
}
```

+   10.29 When a stack is created, what are the initial values in the `elements` array?
+   10.30 When a stack is created, what is the value of variable `size`?

# 10.10 Class Design Guidelines

*Class design guidelines are helpful for designing sound classes.*

This chapter is concerned mainly with object-oriented design. While there are many object-oriented methodologies, UML has become the industry-standard notation for object-oriented modeling, and itself leads to a methodology. The process of designing classes calls for identifying the classes and discovering the relationships among them.

You have learned how to design classes from the examples from this chapter and from many other examples in the preceding chapters. Here are some guidelines.

# 10.10.1 Cohesion

A class should describe a single entity, and all the class operations should logically fit together to support a coherent purpose. You can use a class for students, for example, but you should not combine students and staff in the same class, because students and staff are different entities.

A single entity with too many responsibilities can be broken into several classes to separate responsibilities.