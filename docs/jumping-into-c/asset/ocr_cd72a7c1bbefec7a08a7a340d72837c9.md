The trouble is that the default assignment operator generates the following code:

```
list_one.p_head = list_two.p_head;
```

You can visualize it like so:

![](bbox=[0.11, 0.19, 0.9, 0.29])

Now we have two objects with the same pointer value, and the destructor for each object will try to free the memory associated with that pointer.

When the destructor for list_two runs, it will delete list_two.p_head. (The destructor for list_two runs first because destructors run in the reverse order of constructors, and list_two's constructor ran second.) Then the destructor for list_one will run, deleting list_one.p_head. The problem is that list_two.p_head was already deleted, and if you delete a pointer twice, your program is going to crash!

Clearly once one of the destructors runs, the other list is no longer good! Assignment operators are the way to handle just this kind of situation. So let's see what it should look like.

# The assignment operator

The assignment operator is called when assigning an object to a pre-existing object, such as when you write:

```
list_two = list_one;
```

To implement an assignment operator requires a small amount of new syntax to be able to define an operator. Fortunately, it's not too hairy:

```
LinkedList operator= (LinkedList& lhs, const LinkedList& rhs);
```

This should look a lot like a normal function declaration--this function takes two arguments: a non-const reference to a LinkedList and a const reference to a LinkedList, and it returns a reference to a LinkedList. The only weird thing is the name of the function: operator=. But what this means is that rather than defining a new function, we are defining what it means for the equal sign to be used with the LinkedList class. The first argument is the left-hand side of the equal sign--the thing being assigned to--so it is non-const. The second argument is the right-hand side, and it is the value being assigned (and it should be const, since you don't have a reason to modify it, though making it const is not strictly required):

```
lhs = rhs;
```

The reason for returning a reference to a LinkedList is so that you can chain together assignments: