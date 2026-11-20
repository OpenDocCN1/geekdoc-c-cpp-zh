

This can have surprising consequences. If your code uses the auto-generated default constructor and you then add your own non-default constructor taking one or more arguments, code that depended on the auto-generated default constructor will no longer compile. You have to manually provide a default constructor since the compiler isn't creating one for you anymore.

## Initializing members of the class

Each member of a class needs to be initialized in the constructor. Imagine that we have a string as a member of our ChessBoard class:

```
class ChessBoard
{
public:
    ChessBoard ();

    string getMove ();
    ChessPiece getPiece (int x, int y);
    void makeMove (int from_x, int from_y, int to_x, int to_y);

private:
    PlayerColor _board [ 8 ][ 8 ];
    string __whose_move;
};
```

You can of course simply assign to the __whose_move variable:

```
ChessBoard::ChessBoard ()
{
    __whose_move = "white";
}
```

The actual code that executes here might be a bit surprising though. First, right at the beginning of the ChessBoard constructor, the constructor for __whose_move will be called. This is good because it means that you can safely use any of your class's fields in the constructor--if the constructors of those members weren't called, they couldn't be used--the whole point of the constructor is to make the object usable!

You can pass arguments to the constructor of a class member, if you want, rather than having the default constructor run. The syntax for this is a bit unusual, but it works:

```
ChessBoard::ChessBoard ()
    // the colon is followed by the list of variables, with the argument
    // to the constructor
    : __whose_move ( "white" )
{
    // at this point, __whose_move constructor has been called and it
    // contains the value "white"
}
```

The term for this is an initialization list. We'll see them come up a couple of times, and I'll usually use this syntax when initializing members of a class. Members of the initialization list are separated by commas. For example, if we added a new member to ChessBoard to count the number of moves that had been made, we could initialize it in the initialization list:

```
class ChessBoard
{
public:
    ChessBoard ();
    string getMove ();
    ChessPiece getPiece (int x, int y);
    void makeMove (int from_x, int from_y, int to_x, int to_y);

private:
    PlayerColor _board [8] [8];
    string _whose_move;
    int _move_count;
};
```

```
ChessBoard::ChessBoard ()
// the colon is followed by the list of variables, with the argument
// to the constructor
: _whose_move ( "white" )
, _move_count ( 0 )
{ }
```

## Using the initialization list for const fields

If you declare a field of your class as const, then that field must be initialized in the initialization list:

```
class ConstHolder
{
public:
    ConstHolder (int val);

private:
    const int _val;
};
```

```
ConstHolder::ConstHolder ()
: _val ( val )
{ }
```

You cannot initialize a const field by assigning to it because those fields are already set in stone. The initialization list is the only place where the class is not yet fully formed, and so it's safe to set immutable objects. For that same reason, if you have a field that is a reference, it too must be initialized in the initialization list.

We will come across one more use of initialization lists when we get to inheritance.

## Object destruction

Just as a constructor initializes an object, sometimes you need to have code that cleans up when your object is no longer needed. For example, if your constructor allocates memory (or any other resources), then those resources eventually need to be returned to the operating system when your object is no longer in use. Dealing with this cleanup is called destroying the object, and it takes place in a special method called the destructor. Destructors are called when an object is no longer required—for example, when you call delete on a pointer to that object.

Let's look at an example. Suppose you have a class that represents a linked list. To implement this class, you might have a field that stores the current head of the list:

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

As we've seen in the past, the head node in a linked list, just like other elements, points to memory allocated using new. This means that at some point, if we're done with a LinkedList object, we need a way to clean it up. That's what the destructor is for. Let's see what it would look like to add a destructor to this type. Like the constructor, the destructor has a special name: it is the name of the class, with a tilde (~) in front of it, and like a constructor, the destructor does not have a return value. Unlike a constructor, the destructor never takes any arguments.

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

The code for the destructor is similar to what you've seen before for deleting every item in a linked list, the only difference is that we have a class that has a special method devoted to doing this clean up. But wait, wouldn't it make more sense for each node to clean up its own data? Isn't that the whole point of the destructor? What if we did this?

```
class LinkedListNode
{
public:
    ~LinkedListNode ();
    int val;
    LinkedListNode *p_next;
};

LinkedListNode::~LinkedListNode ()
{
    delete p_next;
}
```

Believe it or not, this code initiates a chain of recursive function calls. What happens is that the call to delete invokes the destructor for the object pointed to by p_next (or does nothing, if p_next is NULL). That destructor, in turns, calls delete and invokes the next destructor. But what's the base case? How will this chain of destruction end? Eventually p_next will be NULL, and at that point, the call to delete will do nothing. So there is a base case—it just happens to be hidden inside the call to delete. Once we have this destructor for LinkedListNode, the destructor for the LinkedList itself simply needs to invoke it:

```
LinkedList::~LinkedList ()
{
    delete _p_head;
}
```

This call to delete starts the recursive chain, until the end of the list.

Now you might be thinking—that's a nice pattern, but why do we need a destructor? Couldn't we have created our own method and called it whatever we wanted? Well, sure, but the destructor has an advantage: it is called for you automatically when the object is no longer needed.

So what does it actually mean for an object to be "no longer needed"? It means one of three things:

- 1) When you delete a pointer to an object
- 2) When the object goes out of scope
- 3) When the object belongs to a class whose destructor is being called

### Destruction on delete

Calling delete makes it quite explicit about when the destructor is called, as you've already seen:

```
LinkedList *p_list = new LinkedList;
delete p_list; // ~LinkedList (the destructor) is called on p_list
```

### Destruction when going out of scope

The second case, an object going out of scope, is an implicit operation. Any time an object is declared in a set of curly braces, it goes out of scope at the end of those curly braces:

```
if ( 1 )
{
    LinkedList list;
} // list's destructor is called here
```

A slightly more complicated example is when an object is declared inside of a function. If the function has a return statement, the destructor is called as part of exiting the function. The way that I think about it is that destructors for objects declared inside a block of code are executed "at the closing curly brace" when that block is exited. A block can be exited when the last statement in the block is done, or if a return statement or a break statement exits the block:

```
void foo ()
{
    LinkedList list;

    // some code...
    if ( /* some condition */ )
        return;
} // list's destructor is called here
```

In this case, even though the return is inside the if statement, I think of the destructor as running when the function "hits" the last curly brace. But what's most important for you to take away is that the destructor is run only once the object is no longer in scope--when it can no longer be referenced without a compiler error.

If you have multiple objects with destructors that need to run at the end of a block of code, the destructors are run in the opposite order that the objects were constructed. For example, in the code

```
{
    LinkedList a;
    LinkedList b;
}
```

The destructor for b is run before the destructor for a.

### Destruction due to another destructor

Finally, if you have an object that is contained inside another class, the destructor for that object is called after running the destructor for the class. For example, if you have a very simple class:

```
class NameAndEmail
{
    /* there would normally be some methods here */
private:
    string _name;
    string _email;
};
```

Here, the destructor for the _name and _email fields will be called once the destructor for

