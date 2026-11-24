# Chapter 11 Categories and Protocols

This is a compiler check here; so assigning an id variable to currentObject would not generate this message because the compiler has no way of knowing whether the object stored inside an id variable conforms to the drawing protocol.

You can list more than one protocol if the variable will hold an object conforming to more than one protocol, as in this line:

```
```
id <NSCopying, NSCoding> myDocument;
```
```

When you define a protocol, you can extend the definition of an existing one. This protocol declaration says that the Drawing3D protocol also adopts the Drawing protocol:

```
```
@protocol Drawing3D <Drawing>
```
```

Thus, whichever class adopts the Drawing3D protocol must implement the methods listed for that protocol, as well as the methods from the Drawing protocol.

Finally, a category also can adopt a protocol, like this:

```
```
@interface Fraction (Stuff) <NSCopying, NSCoding>
```
```

Here Fraction has a category, Stuff (okay, not the best choice of names!), that adopts the NSCopying and NSCoding protocols.

As with class names, protocol names must be unique.

# Informal Protocols

You might come across the notion of an informal protocol in your readings. This is really a category that lists a group of methods but does not implement them. Everyone (or just about everyone) inherits from the same root object, so informal categories are often defined for the root class. Sometimes informal protocols are also referred to as abstract protocols.

If you look at the header file <NScriptWhoseTests.h>, you might find some method declarations that look like this:

```
```
@interface NSObject (NSCopyComparisonMethods)
- (BOOL)isEqualTo:(id)object;
- (BOOL)isLessThanOrEqualTo:(id)object;
- (BOOL)isLessThan:(id)object;
- (BOOL)isGreaterThanOrEqualTo:(id)object;
- (BOOL)isGreaterThan:(id)object;
- (BOOL)isGreaterThan:(id)object;
- (BOOL)isEqualTo:(id)object;
- (BOOL)isLike:(NSString *)object;
- (BOOL)isInstanceVariable:(NSString *)object;
End
```
```

This defines a category called NSCopyComparisonMethods for the NSObject class. This informal protocol lists a group of methods (here, nine are listed) that can be implemented as part of this protocol. An informal protocol is really no more than a grouping of methods