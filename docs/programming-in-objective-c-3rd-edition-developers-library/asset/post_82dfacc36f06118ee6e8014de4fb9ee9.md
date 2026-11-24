
if one method returned an object and the other returned an integer, for example. If the inconsistency between two methods is just a different type of object (for example, the Fraction’s add: method takes a Fraction object as its argument and returns one, and the Complex’s add: method takes and returns a Complex object), the compiler will still generate the correct code because memory addresses (that is, pointers) are passed as references to objects anyway.

## Asking Questions About Classes

As you start working with variables that can contain objects from different classes, you might need to ask questions such as the following:

- Is this object a rectangle?
- Does this object support a print method?
- Is this object a member of the Graphics class or one of its descendants?

You can then use the answers to these questions to execute different sequences of code, avoid an error, or check the integrity of your program while it’s executing.

Table 9.1 summarizes some of the basic methods that the NSObject class supports for asking these types of questions. In this table, class-object is a class object (typically generated with the class method), and selector is a value of type SEL (typically created with the @selector directive).

| Method | Question or Action |
|---|---|
| -[BOOL] isKindOfClass: class-object | Is the object a member of class-object or a descendant? |
| -[BOOL] isMemberOfClass: class-object | Is the object a member of class-object? |
| -[class-object] respondsToSelector: selector | Can the object respond to the method specified by selector? |
| +[BOOL] instancesRespondToSelector: selector | Can instances of the specified class respond to selector? |
| +[BOOL] isSubclassOfClass: class-object | Is the object a subclass of the specified class? |
| -(id) performSelector: selector | Apply the method specified by selector. |
| -(id) performSelector: selector withObject: object | Apply the method specified by selector, passing the argument object. |
| -(id) performSelector: selector withObject: object1 withObject: object2 | Apply the method specified by selector with the arguments object1 and object2. |

Other methods are not covered here. One enables you to ask whether an object conforms to a protocol (see Chapter 11, “Categories and Protocols”). Others enable you to ask about dynamically resolving methods (not covered in this text).

To generate a class object from a class name or another object, you send it the class message. So to get a class object from a class named Square, you write the following:

```
[Square class]
```

If mySquare is an instance of Square object, you get its class by writing this:

```
[mySquare class]
```

To see whether the objects stored in the variables obj1 and obj2 are instances from the same class, you write this:

```
if ([obj1 class] == [obj2 class])
```

...

To see if the variable myFract is a Fraction class object, you test the result from the expression, like this:

```
[myFract isMemberOfClass: [Fraction class]]
```

To generate one of the so-called selectors listed in Table 9.1, you apply the @selector directive to a method name. For example, the following produces a value of type SEL for the method named alloc, which you know is a method inherited from the NSObject class:

```
@selector (alloc)
```

The following expression produces a selector for the setTo:over: method that you implemented in your Fraction class (remember those colon characters in the method names):

```
@selector (setTo:over:)
```

To see whether an instance of the Fraction class responds to the setTo:over: method, you can test the return value from the expression, like this:

```
[Fraction instancesRespondToSelector: @selector (setTo:over:)]
```

Remember, the test covers inherited methods, not just one that is directly defined in the class definition.

The performSelector: method and its variants (not shown in Table 9.1) enable you to send a message to an object, where the message can be a selector stored inside a variable. For example, consider this code sequence:

```
SEL action;
id graphicObject;
...
action = @selector (draw);
...
[graphicObject performSelector: action];
```

In this example, the method indicated by the SEL variable action is sent to whatever graphical object is stored in graphicObject. Presumably, the action might vary during program execution—perhaps based on the user's input—even though we've shown the action as draw. To first ensure that the object can respond to the action, you might want to use something like this:

```
if ([graphicObject respondsToSelector: action] == YES)
    [graphicObject performSelector: action]
else
    // error handling code here
```

**Note**

The respondsToSelector: method is used extensively in iOS for implementing the concept of delegation. As you'll learn in Chapter 10, “More on Variables and Data Types,” the system will often give you the option to implement one or more methods in your class to handle certain events or provide certain information (such as the number of sections in a table). In order for the system to determine whether you have in fact implemented a particular method, it will use respondsToSelector: to see if it can delegate the handling of the event to your method. If you didn't implement the method, it will take care the event itself, using whatever is defined as the default behavior.

You can employ other strategies as well: You can forward the message to another object to handle using the forwardInvocation: method, but covering how to do this is beyond the scope of this text.

Program 9.3 asks some questions about the Square and Rectangle classes defined in Chapter 8, “Inheritance.” Try to predict the results from this program before looking at the actual output (no peeking!).

### Program 9.3

```
#import "Square.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    Square *mySquare = [[Square alloc] init];

    // isMemberOf:

    if ( [mySquare isMemberOfClass: [Square class]] == YES )
        NSLog (@"mySquare is a member of Square class");

    if ( [mySquare isMemberOfClass: [Rectangle class]] == YES )
        NSLog (@"mySquare is a member of Rectangle class");

    if ( [mySquare isMemberOfClass: [NSObject class]] == YES )
        NSLog (@"mySquare is a member of NSObject class");

    // isKindOf:

    if ( [mySquare isKindOfClass: [Square class]] == YES )
        NSLog (@"mySquare is a kind of Square");

    if ( [mySquare isKindOfClass: [Rectangle class]] == YES )
        NSLog (@"mySquare is a kind of Rectangle");

    if ( [mySquare isKindOfClass: [NSObject class]] == YES )
        NSLog (@"mySquare is a kind of NSObject");

    // respondsTo:

    if ( [mySquare respondsToSelector: @selector (setSide:)] == YES )
        NSLog (@"mySquare responds to setSide: method");

    if ( [mySquare respondsToSelector: @selector (setWidth:andHeight:)] == YES )
        NSLog (@"mySquare responds to setWidth:andHeight: method");

    if ( [Square respondsToSelector: @selector (alloc)] == YES )
        NSLog (@"Square class responds to alloc method");

    // instancesRespondTo:

    if ([Rectangle instancesRespondToSelector: @selector (setSide:)] == YES)
        NSLog (@"Instances of Rectangle respond to setSide: method");

    if ([Square instancesRespondToSelector: @selector (setSide:)] == YES)
        NSLog (@"Instances of Square respond to setSide: method");

    if ([Square isSubclassOfClass: [Rectangle class]] == YES)
        NSLog (@"Square is a subclass of a rectangle");

    [mySquare release];
    [pool drain];
    return 0;
}
```

Make sure you build this program with the implementation files for the Square, Rectangle, and XYPoint classes, which were all presented in Chapter 8.

### Program 9.3 Output

```
mySquare is a member of Square class
mySquare is a kind of Square
mySquare is a kind of Rectangle
mySquare is a kind of NSObject
mySquare responds to setSide: method
mySquare responds to setWidth:andHeight: method
Square class responds to alloc method
Instances of Square respond to setSide: method
Square is a subclass of a rectangle
```
