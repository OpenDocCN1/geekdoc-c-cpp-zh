
a message to an object is a bit like calling a function in a functional language. However, some messages, called mutators, may result in a change of state in the receiver object, whereas a function call simply returns a value to the caller. The process of sending and receiving messages is also called message passing. The set of messages that an object recognizes is sometimes called its interface.

The syntax of Smalltalk message passing is quite simple but somewhat unconventional. The object receiving the message is written first, followed by the message name (also called a selector) and any arguments. The elements of an expression containing objects and messages are typically read and evaluated from left to right. For example, we can create a new set object by sending the message new to Smalltalk's built-in Set class, as follows:

```
Set new "Returns a new set object"
```

Note that a class name is capitalized and a message name is not. Smalltalk comments are enclosed in double quotation marks. Any of the code examples in this subsection can be evaluated by entering them in a Smalltalk transcript window and selecting the Show it option from the Smalltalk menu. We use the Smalltalk/V syntax throughout this discussion.

We can examine the number of elements in a new set by sending the size message to this object:

```
Set new size "Returns 0"
```

In this code, the Set class receives the new message, which returns an instance of Set, as before. This object in turn receives the size message, which returns an integer object. The message new is also called a class message, because it is sent to a class, whereas the message size is called an instance message, because it is sent to an instance of a class. These messages are also examples of unary messages, in that they expect no arguments.

Messages that expect arguments are called keyword messages. For example, we can see whether a new set contains a given element by sending it the includes: message. This message expects a single argument, the object that is the target of the search. In the next example, a set is asked if it includes the string 'Hello':

```
Set new includes: 'Hello' "Returns false"
```

Note that the name of a keyword message ends in a colon (:). If there is more than one argument, another keyword must precede each argument. The arguments to a keyword message are evaluated before the message is sent. The following example adds a string to a new set object:

```
Set new add: 'Ken' "This set now includes 'Ken'"
```

The add: message is an example of a mutator, which changes the state of the receiver object. A slightly more complicated example creates a new array of 10 elements and stores the value 66 at the first position in the array. The code first sends the class message new: to the Array class to instantiate an array of 10 positions (each of which contains the default value nil). This array then receives the instance message at:put: to store an integer at the array's first position.

```
(Array new: 10) at: 1 put: 66 "Stores 66 at the first position in the array"
```

The keyword message at:put: expects two arguments. The first one is the index of an object in the array. The second one is the object to be placed at that index. Unary messages have a higher precedence than keyword messages, and parentheses can be used for clarity or to override precedence. Note that the last example requires parentheses to distinguish the two keyword messages. Without the parentheses, the interpreter would treat new:at:put: as a class message for the Array class. This would generate an unrecognized message error.

Smalltalk also provides a small set of binary messages that allow the programmer to write arithmetic and comparison expressions using conventional infix notation. For example, each of the expressions:

- 3 + 4 "Returns 7"
- 3 < 4 "Returns true"

is actually syntactic sugar for a keyword message that is sent to the first integer object (the receiver). The second integer object is the argument to the message. Binary messages have a lower precedence than keyword messages.

As in many other languages, the programmer can use variables to refer to objects. They can also use sequences of statements to organize code. The next code segment assigns a new array of five positions to a temporary variable and then sends five messages in separate statements to reset its contents:

```
| array |
array := Array new: 5. "Create an array of 5 positions"
array at: 1 put: 10. "Run a sequence of 5 replacements"
array at: 2 put: 20.
array at: 3 put: 30.
array at: 4 put: 40.
array at: 5 put: 50
```

Temporary variables are introduced between vertical bars and are not capitalized. Statements are separated by a period. As in Lisp, Smalltalk variables have no assigned data type; any variable can name any thing. Note also that Smalltalk's assignment operator, :=, is written as in Pascal and Ada.

When a sequence of messages is sent to the same object, we can use a semicolon to cascade the messages:

```
| array |
array := Array new: 5. "Create an array of 5 positions"
array at: 1 put: 10. "Run a sequence of 5 replacements, cascaded"
at: 2 put: 20;
at: 3 put: 30;
at: 4 put: 40;
at: 5 put: 50
```

As in many other languages (Lisp, Java, and Python), Smalltalk's variables use reference semantics rather than value semantics. In reference semantics, a variable refers to an object, whereas in value semantics (see languages like Ada and C++), a variable is or contains an object. Thus, an assignment of one Smalltalk variable to another does not transfer a copy of the object itself, as in Ada or C++, but just establishes another reference (essentially an alias) to the same object. Copying requires an explicit instantiation of a new object with the same attributes as the original. Smalltalk includes two operators, = for equality and == for object identity, to distinguish the two relations. They are illustrated in the next code segment, which uses Smalltalk's #() notation for a literal array:

```
| array alias clone |
array := #(0 0).     "Create an array containing two integers"
alias := array.      "Establish a second reference to the same object"
clone := #(0 0).     "Create a copy of the first array object"
array == alias.      "true, they refer to the exact same object"
array = alias.       "true, because they are =="
array = clone.       "true, because they refer to distinct objects with"
                     "the same properties"
array == clone       "false, because they refer to distinct objects"
alias at: 1 put: 1.  "The second array object now contains 1 and 0"
array = clone        "false, because the two array objects no longer"
                     "have the same properties"
```

The sharing of objects in reference semantics enhances the efficiency of object-oriented programs, at the cost of possible safety problems because of aliasing. This is not a problem for functional languages, because they allow no side effects on objects.

Ideally, the code to initialize array elements should run as a loop, which would work for an array of any size. The next code segment shows a to:do: loop that sets the object at each position in an array to a new value. This loop is similar to an index-based For loop in other languages.

```
| array |
array := Array new: 100.   "Instantiate an array of 100 positions"
1 to: array size do: [:i |   "Index-based loop sets the element at each i"
    array at: i put: i * 10]
```

The message to:do: is sent to an integer, which represents the lower bound of the iteration. The argument associated with the keyword to: is also an integer, representing the iteration’s upper bound (in this case, the size of the array). The argument associated with the keyword do: is a Smalltalk block. A block, which is enclosed in brackets [:], is an object that contains the code that executes on each pass through the loop. Blocks are similar to lambda forms in Scheme, in that they can contain arguments in the form of block variables. The to:do: block in our example contains the block variable i, which receives each value in the range between the lower bound and the upper bound during the execution of the loop. On each pass through the to:do: loop, Smalltalk sends block the value: message, with the next number in the series as an argument. The remaining code in a block can be any sequence of statements. As you can see, even control statements are expressed in terms of message passing in Smalltalk.

Other types of control statements, such as if/else statements and while loops, are also expressed in terms of keyword messages in Smalltalk. The next code segment uses the ifTrue:ifFalse: message to set the array cells at the odd positions to 1 and at the even positions to 2:
