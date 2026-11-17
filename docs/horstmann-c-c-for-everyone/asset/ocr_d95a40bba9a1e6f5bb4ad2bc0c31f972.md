When implementing a linked list, we need to define list, node, and Iterator classes.

```
class Node
{
public:
   Node(string s);
private:
   string data;
   Node* previous;
   Node* next;
   friend class List;
   friend class Iterator;
};
```

A list node contains pointers to the next and previous nodes.

Note the friend declarations. They indicate that the List and Iterator member functions are allowed to inspect and modify the data members of the Node class, which we will write presently.

A class should not grant friendship to another class lightly, because it breaks the privacy protection. In this case, it makes sense, though, because the list and iterator functions do all the necessary work and the node class is just an artifact of the implementation that is invisible to the users of the list class. Note that no code other than the member functions of the list and iterator classes can access the data members of the node class, so the data integrity is still guaranteed.

A list object holds the locations of the first and last nodes in the list:

A list object contains pointers to the first and last nodes.

```
class List
{
public:
   List();
   void push_back(string data);
   void insert(Iterator pos, string s);
   Iterator erase(Iterator pos);
   Iterator begin();
   Iterator end();
private:
   Node* first;
   Node* last;
   friend class Iterator;
};
```

If the list is empty, then the first and last pointers are NULL. Note that a list object stores no data; it just knows where to find the node objects that store the list contents.

Finally, an iterator denotes a position in a list. It holds a pointer to the node that denotes its current position, and a pointer to the list that created it. Our iterator class uses member functions get, next, previous, and equals instead of operators *, ++, --, and ==. For example, we will call pos.next() instead of pos++.

An iterator contains a pointer to the current node, and to the list that contains it.

```
class Iterator
{
public:
   Iterator();
   string get() const;
   void next();
   void previous();
   bool equals(Iterator b) const;
private:
   Node* position;
   List* container;
   friend class List;
};
```