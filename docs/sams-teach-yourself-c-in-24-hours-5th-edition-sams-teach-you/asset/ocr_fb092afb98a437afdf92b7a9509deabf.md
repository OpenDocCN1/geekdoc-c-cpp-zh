```
What value (0 to stop)? 0
This cat is 2 years old
This cat is 5 years old
This cat is 7 years old
This cat is 9 years old
This cat is 13 years old

2
5
7
9
13

*************
Deleting Data object with value: 13
Deleting Data object with value: 9
Deleting Data object with value: 7
Deleting Data object with value: 5
Deleting Data object with value: 2
Deleting 13 year old Cat.
Deleting 9 year old Cat.
Deleting 7 year old Cat.
Deleting 5 year old Cat.
Deleting 2 year old Cat.
```

The first thing to notice is the striking similarity to the LinkedList program in Hour 19.

The biggest change is that each of the class declarations and member functions is now preceded by

```
template class <T>
```

This tells the compiler that you are parameterizing this list on a type that you will define later, when you instantiate the list. For example, the declaration of the Node class now becomes

```
template <class T>
class Node
```

This indicates that Node will not exist as a class in itself, but rather that you will instantiate Nodes of Cats and Nodes of Data objects. The actual type you'll pass in is represented by T.

Thus, InternalNode becomes InternalNode<T> (read that as “InternalNode of T”). And InternalNode<T> points not to a Data object and another Node; rather, it points to a T (whatever type of object) and a Node<T>. You can see this on lines 113–114.