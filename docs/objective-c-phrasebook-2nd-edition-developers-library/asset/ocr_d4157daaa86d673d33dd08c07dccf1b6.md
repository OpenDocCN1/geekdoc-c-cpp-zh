intended to be used with C libraries, rather than as a standalone language. Now, most Objective-C code uses something based on the NeXT Foundation framework—either Apple’s Foundation, the GNUstep Base library, or libFoundation—as a standard library. This provides things like reference-counted memory management, standard data structures, forwarding mechanisms, and so on. Much of what you would think of as part of the Objective-C language is really provided by the Foundation framework. It is possible to use Objective-C without Foundation, but it’s the sort of thing people do to prove that they can, not because it’s actually an intelligent thing to do.

# Declaring Objective-C Types

```
NSMutableArray *mutableArray = [NSMutableArray
new];
NSArray *array = mutableArray;
NSObject *object = array;
id obj = mutableArray;
mutableArray = (NSMutableArray*)object;
```

From: cast.m

Objective-C, as its name implies, adds objects to C. Specifically, objects following the Smalltalk model, which are instances of classes. Objects are always allocated on the heap and so are