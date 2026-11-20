method called the destructor. Destructors are called when an object is no longer required—for example, when you call delete on a pointer to that object.

Let's look at an example. Suppose you have a class that represents a linked list. To implement this class, you might have a field that stores the current head of the list:

```
```cpp
struct LinkedListNode
{
    int val;
    LinkedListNode *p_next;
};

class LinkedList
{
public:
    LinkedList (); // constructor
    void insert (int val); // adds a node

private:
    LinkedListNode *_p_head;
};
```
```

As we've seen in the past, the head node in a linked list, just like other elements, points to memory allocated using new. This means that at some point, if we're done with a LinkedList object, we need a way to clean it up. That's what the destructor is for. Let's see what it would look like to add a destructor to this type. Like the constructor, the destructor has a special name: it is the name of the class, with a tilde (~) in front of it, and like a constructor, the destructor does not have a return value. Unlike a constructor, the destructor never takes any arguments.

```
```cpp
class LinkedList
{
public:
    LinkedList (); // constructor
    ~LinkedList (); // destructor, notice the tilde (~)

    void insert (int val); // adds a node

private:
    LinkedListNode *_p_head;
};
```
```

```
```cpp
LinkedList::~LinkedList ()
{
    LinkedListNode *p_itr = _p_head;
    while ( p_itr != NULL )
    {
        LinkedListNode *p_tmp = p_itr->p_next;
        delete p_itr;
        p_itr = p_tmp;
    }
}
```
```

The code for the destructor is similar to what you've seen before for deleting every item in a linked list,