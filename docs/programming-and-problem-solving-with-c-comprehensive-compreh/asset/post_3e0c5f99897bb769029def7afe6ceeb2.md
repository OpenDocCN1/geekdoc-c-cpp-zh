

```cpp
void List::Delete(ItemType item)
{
    NodePtr prevPtr = NULL;    // Trailing pointer
    NodePtr currPtr = dataPtr; // Loop control pointer
    while (currPtr != NULL && currPtr->component != item)
    {
        prevPtr = currPtr;
        currPtr = currPtr->link;
    }
    if (currPtr != NULL)
    {
        // Item is found
        if (currPtr == dataPtr)
            dataPtr = currPtr->link; // Item is in first node
        else
        {
            prevPtr->link = currPtr->link;
            if (currPtr == lastPtr)
                lastPtr = prevPtr;   // Item is in last node
            delete currPtr;
            length--;
        }
    }
}
```

```cpp
void List::ResetList()
{
    currentPos = dataPtr;
}
```

```cpp
ItemType List::GetNextItem()
{
    ItemType item;
    item = currentPos->component;
    currentPos = currentPos->link;
    return item;
}
```

```cpp
int List::GetLength() const
{
    return length;
}
```

```cpp
bool List::IsEmpty() const
{
    return (dataPtr == NULL);
}
```

```cpp
bool List::HasNext() const
{
    return (currentPos != NULL);
}
```

```cpp
//****************************************************
bool List::IsFull() const
{ return false; }
//****************************************************

bool List::IsThere(ItemType item) const
{
    NodePtr currPtr = dataPtr;   // loop control pointer

    while (currPtr != NULL && currPtr->component != item)
        currPtr = currPtr->link;
    if (currPtr != NULL)
        return true;
    else
        return false;
}
```

The same driver was used with this implementation, and here is the output. If you look back to the last chapter, you will see the output is identical.

![](img/bd41361c8cd4e736eeb035c1237fbe0f_990_0.png)

## QUICK CHECK

- 14.4.1 What are the general steps necessary to insert a new node into a linked list following a specific node? (pp. 736–737)
- 14.4.2 What are the general steps necessary to delete a node from a linked list following a specific node? (pp. 738–739)
- 14.4.3 Write C++ code to traverse from beginning to end a linked list whose first element is pointed to by the variable head printing out the value of each node. Assume that each node consists a variable called value for the value and link for the link to the next node. (pp. 737–738)
- 14.4.4 What does the IsFull method of a linked list return and why? (p. 741)

## 14.5 Destructors and Copy-Constructors

Classes whose objects manipulate dynamic data on the free store should provide three special operations: a constructor, a destructor, and a copy-constructor. You are familiar with constructors; now we look at the other two operations.

### Destructor

The purpose of the destructor is to deallocate the nodes in a dynamic linked list when a List class object is destroyed. Without a destructor, the linked list would be left behind on the free store, still allocated but inaccessible. The code for the destructor is easy to write. We just traverse the list, deleting nodes as we go along. Note that the destructor is defined exactly like a constructor except that it has a tilde (~) before the class name.

```cpp
List::~List()
// Destructor
// Post: All linked list nodes have been deallocated
{
    NodePtr tempPtr;
    NodePtr currPtr = dataPtr;
    while (currPtr != NULL)
    {
        tempPtr = currPtr;
        currPtr = currPtr->link;
        delete tempPtr;
    }
}
```

### Shallow Versus Deep Copying

When we introduced arrays, we said that you could assign one array to another, but you wouldn’t get what you expect. That’s because you would just be copying the *address* of one array into another, not the *contents* of the array. The same is true of a linked list. After the following operations

```cpp
List listOne;
List listTwo;
...
listOne = listTwo;
```

**listOne** just points to the first node of **listTwo**. With the built-in assignment operator (=), assignment of one class object to another copies only the class members; it does not copy any data pointed to by the class members. See FIGURE 14.6.

The result is called a **shallow copy** operation: The pointer is copied, but the pointed-to data is not. Shallow copying is perfectly fine if none of the class members are pointers. In the preceding example, **length**, **currentPos**, and **lastPtr** are copied as you would expect. But if one or more members are pointers to dynamic data, then shallow copying may not give the results you expect. Only the external pointer to the list (**dataPtr**) is copied into **listOne**, not the list to which it points. Thus there is only one copy of the linked list, not two as you would expect when copying one instance to another. In addition, the dynamic data originally pointed to by the **listOne** object has been left inaccessible. See Figure 14.6.

Shallow copy An operation that copies one class object to another without copying any pointed-to data.

![](img/bd41361c8cd4e736eeb035c1237fbe0f_993_0.png)

FIGURE 14.6 Shallow Copy (Initial State)

![](img/bd41361c8cd4e736eeb035c1237fbe0f_993_1.png)

FIGURE 14.6 Shallow Copy After Executing listOne = listTwo;

What we really want is a **deep copy** operation—one that duplicates not only the class members, but also the pointed-to data.

Deep copy An operation that not only copies one class object to another, but also makes copies of any pointed-to data.

### Copy-Constructor

As we have just discussed, the built-in assignment operator (=) leads to a shallow copy when class data members point to dynamic data. The issue of deep versus shallow copying also can crop up in another context: initialization of one class object by another. C++ defines initialization to mean the following:

- 1. Initialization in a variable declaration:

```cpp
Name name1("Kenneth", "Charles", "Smith"); Name name2 = name1;
```

- 2. Passing a copy of an argument to a parameter (that is, passing by value)

- 3. Returning an object as the value of a function:

```cpp
return someObject;
```

By default, C++ performs such initializations using shallow copy semantics. In other words, the newly created class object is initialized via a member-by-member copy of the old object without regard for any data to which the class members may point. Both name1 and name2 point to the same three strings; they do not each point to separate copies of the strings.

To handle this situation, C++ supports a special kind of constructor known as a copy-constructor. In a class declaration, its prototype has the following form:

```cpp
class SomeClass
{
public:
...
...
SomeClass(const SomeClass& someObject); // Copy-constructor
...
...
};
```

Notice that the function prototype does not use any special words to suggest that this is a copy-constructor. You simply have to recognize the pattern of symbols: the class name followed by a parameter list, which contains a single const reference parameter of its own type:
const SomeClass&

The copy-constructor is more challenging to write than the destructor. Before we look at this task, we must stress the importance of providing a copy-constructor whenever we also provide a destructor. Pretend that List doesn't have a copy-constructor, and suppose that a client passes a class object to a function using pass by value. (Remember that passing an argument by value sends a copy of the value of the argument to the function.) Within the function, the parameter is initialized to be a copy of the caller's class object, including the caller's value of the private external pointer to the list. At this point, both the argument and the parameter are pointing to the same dynamic linked list. When the client function returns, the class destructor is invoked for the parameter, destroying the only copy of the linked list. Upon return from the function, the caller's linked list has disappeared!

By providing a copy-constructor, we ensure deep copying of an argument to a parameter whenever a pass by value occurs. The implementation of the copy-constructor, shown next, employs a commonly used algorithm for creating a new linked list as a copy of another: We set up the external pointer to the new list and copy the first node. We then use a While loop to traverse the original list, copying each node and linking the copy into the new list.

