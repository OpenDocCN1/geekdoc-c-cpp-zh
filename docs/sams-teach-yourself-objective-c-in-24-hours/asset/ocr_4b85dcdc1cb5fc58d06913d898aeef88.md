id is the ultimate weakly typed variable; it could be any class. That is why it is used as the return type from alloc. alloc is a class method on NSObject so if you call it on an NSArray, you get an instance of NSArray returned through id.

# NOTE

# instanceType

A new keyword, instanceType, is available when working with related result types. By convention, methods beginning with names such as init and alloc always return objects that are an instance of the class type that receives the message. Thus, [MyClass init] returns an instance of MyClass. Init is declared as returning an id, but with this convention it is the related type. You can now use instanceType instead of id to specify that the returned value is the same type as the receiver’s type (that is, MyClass in this example). Because instanceType turns out to be more specific than id at compile time, it is preferable to use in these cases because it can allow for more error checking. As you can see from the examples in this hour, many types of the code you write already use specific variables of the correct type; however, instanceType in declarations of your own methods can make that more likely.

# Nesting Messages

Messages can be nested within one another. You could write the following:

```
myObject = [MyClass alloc];
myObject = [myObject init];
```

This would use the class method of MyClass to allocate a new instance of MyClass, which you immediately assign to myObject.

You can nest them together as follows:

```
myObject = [[MyClass alloc] init];
```

The rules for nesting square brackets are the same as for nesting parentheses — the innermost set is evaluated first.

# TIP

Xcode gives you a big assist by enabling you to set a preference to match brackets as you type.

# Looking at Method Signatures and Parameters

alloc and init are very good basic examples because they have no parameters. Most methods in any language do have parameters. For example, you can write an area function that takes two parameters (height and width) and returns the product as its return value.