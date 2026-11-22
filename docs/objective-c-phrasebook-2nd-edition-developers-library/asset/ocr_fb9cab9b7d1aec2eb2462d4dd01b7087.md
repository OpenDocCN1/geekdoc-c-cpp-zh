instance of an NSEnumerator subclass.

Note: If you are coming from Java, mentally substitute the word iterator for enumerator and you will find most of the patterns you are familiar with still work.

You can get an enumerator for a collection by sending it an -objectEnumerator message. This object is very simple. It responds to only two messages, and you're only ever likely to use one of them: -nextObject. This returns the next object in the collection, or nil if you've already enumerated all the objects that a collection contains.

With Objective-C 2, Apple introduced fast enumeration. You can use this with any collections that implement the NSFastEnumeration protocol. This protocol defines a method for getting several objects with a single message send. The exact number is defined by the caller and the receiver. The compiler allocates a buffer and passes a pointer to it to the receiver. The receiver may then copy some objects into this buffer or, if it stores data internally as a C array (or a group of arrays), return a pointer to its internal store.

The method in this protocol is used by a new flow-control construct, the for..in loop. When you use this, the compiler will produce two nested loops. In the outer loop, it will call the