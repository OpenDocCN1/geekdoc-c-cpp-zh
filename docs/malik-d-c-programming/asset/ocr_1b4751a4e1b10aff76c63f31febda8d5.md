```
return x;
else
return y;
}
```

# Sample Run:

Line 1: Larger of 5 and 6 = 6
Line 2: Larger of A and B = B
Line 3: Larger of 5.6 and 3.2 = 5.6
Line 6: Larger of Hello and Happy = Hello

# Class Templates

Like function templates, class templates are used to write a single code segment for a set of related classes. For example, in Chapter 10, we defined a list as an ADT; our list element type was int. If the list element type changes from int to, say, char, double, or string, we need to write separate classes for each element type. For the most part, the operations on the list and the algorithms to implement those operations remain the same. Using class templates, we can create a generic class listType, and the compiler can generate the appropriate source code for a specific implementation.

The syntax we use for a class template is:

```
template <class Type>
class declaration
```

Class templates are called parameterized types because, based on the parameter type, a specific class is generated.

The following statements define listType to be a class template:

```
template <class elemType>
class listType
{
public:
bool isEmpty() const;
//Function to determine whether the list is empty.
//Postcondition: Returns true if the list is empty,
// otherwise it returns false.
//
bool isFull() const;
//Function to determine whether the list is full.
//Postcondition: Returns true if the list is full,
// otherwise it returns false.
//
bool search(const elemType& searchItem) const;
//Function to search the list for searchItem.
//Postcondition: Returns true if searchItem
// is found in the list, and
// false otherwise.
//
```