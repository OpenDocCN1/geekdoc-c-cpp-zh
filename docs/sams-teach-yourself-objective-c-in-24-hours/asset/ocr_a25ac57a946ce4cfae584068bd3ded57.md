Keep in mind that the code that implements collections in Cocoa and Cocoa Touch is some of the oldest code in the frameworks. It has been optimized extensively over time, and it is used all through the operating systems and various software products. Sometimes, engineers are cautious about using tools such as collections because they understand the complexity of the operations that are performed behind the scenes, and they might fear that the convenience of using a tool such as a collection is counterbalanced by performance issues. If you are worried about the performance of collections, create a small testbed app and test it. In most cases, you will find that your fears are exaggerated. And, if you do find that collections are not giving you the performance that you want (this is sometimes the case with very large collections), take a look at Core Data, which might be just what you need.

# Using the Common Collection Creation Methods

These methods are implemented by all three collection classes; the only difference is in the name of the method.

You can create a collection instance using a class factory method like this (there are similar ones for other collections):

+   + (instancetype)array

There also are factory methods that convert data from other collections and even files into the newly created collection as in this method:

+   + (instancetype)arrayWithArray: (NSArray *)anArray:

Unless you are creating mutable versions of collections, you almost always create them with a method such as this one that populates the collection. However with an immutable instance, you do get one chance to modify it with an init method if you have created it using alloc rather than the simple factory method such as array. The init methods parallel the factory methods. Thus, just as there is an arrayWithArray: factory method, there is an initWithArray:.

You can create a collection instance using an existing collection:

+   + (instancetype)arrayWithArray: (NSArray *)anArray

+   + (instancetype)setWithSet:(NSSet *)set

+   + (instancetype)dictionaryWithDictionary: (NSDictionary *)otherDictionary

There are more of these in the documentation for each collection class.

There is a trio of methods that enable you to create a set or array with a single object, with a comma-delimited list of objects that ends with nil, or with a C array of objects (in this case, you specify the count of objects to be used):

+   + (instancetype)arrayWithObject:(id)anObject

+   + (instancetype)arrayWithObjects:(id)firstObj, ...

+   + (instancetype)arrayWithObjects:(const id [])objects count:(NSUInteger)count