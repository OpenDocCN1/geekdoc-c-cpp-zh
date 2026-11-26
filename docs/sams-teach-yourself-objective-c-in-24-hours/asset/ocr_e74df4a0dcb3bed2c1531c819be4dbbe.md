Other languages generally specify a name and a type for each parameter, and so does Objective-C. However, it adds another dimension: It labels each parameter.

This labeling means that the code is more readable, but you do have to understand what is going on when there is more than one parameter. When there is no parameter, the message is simply the receiver and the name of the method:

```
[myObject init];
```

If there is a parameter, it follows the method name. In the message, a colon precedes the parameter itself. For example, in NSSet, you can initialize a set with an NSArray using code like this:

```
mySet = [NSSet alloc];
[mySet initWithArray: myArray];
```

The declaration needs to specify not only the parameter name, which is used in the code of the method, but also its type:

```
(instanceType)initWithArray: (NSArray *)array;
```

The second and subsequent parameters are also labeled. The difference is that the first parameter is labeled in effect by the name of the method. If you add more parameters, their names and types are needed; they are preceded by a keyword (which, in the case of the first parameter is the method name). Here is another NSSet method. It initializes an NSSet to the elements of another NSSet (the first parameter). The second parameter specifies whether the elements of the first set are to be copied or not.

Here is a typical invocation:

```
[mySet initWithSet: aSet copyItems:YES];
```

Here is the declaration:

```
(instanceType)initWithSet: (NSSet *)set copyItems: (BOOL)flag
```

In documentation (and in this book), the signature sometimes is compressed to be the result, method name, and parameters so that the previous declaration is shown as

```
(instanceType)initWithSet:copyItems:
```

# Allocating and Initializing Objects

The messages shown in this hour have demonstrated how you can allocate and initialize objects. Because these processes are used so extensively in Objective-C, it is worthwhile to take a few moments to look more carefully at these messages.