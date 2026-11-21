```
val s3 = "the plow." : string
- val s2 = "a3";
val it = "The cut worm forgives the plow." : string
```

Chapter 15 went on to implement a derived Java class named PeekableStack. This class inherits from Stack and adds a peek method for peeking at the top of the stack without popping the element off. If Peek is added to the message type, the same thing can be implemented in ML this way:

```
fun peekableStack top Peek = top GetData
| peekableStack top message = stack top message;
```

peekableStack “inherits” the behavior of stack for everything except the new Peek message.

The example above uses messages for communicating with objects, passes unhandled messages back to a “superclass” to get the effect of inheritance, and does not use much typing. All the messages have the same type, all the objects have the same type, and all the responses have the same type. Consequently, an incorrect message to an object or an incorrect response would not be caught at compile time. The approach is a bit like a classical implementation of the Smalltalk language (which is not statically type checked at all). It is not the only way, or even the best way, to do object-oriented programming in ML. It merely illustrates that it is possible to develop an object-oriented programming style in ML. Not natural, perhaps, but possible.

# Non-Object-Oriented Java

Java forces a programmer to create classes (or at least one class) and to write methods for it (or at least one method). But that does not guarantee that the resulting program is object oriented—not at all. To illustrate the point, here is a non-object-oriented implementation of the stack of strings in Java. It still uses the classes named Node and Stack, as follows:

```
public class Node {
public String data; // Each node has a String...
public Node link; // ...and a link to the next Node
}
```

```
public class Stack{
public Node top; // The top node in the stack
}
```