This pattern is commonly used in conjunction with accessor methods, methods that set or get the value of an instance variable. Although methods have direct access to an object’s instance variables, there are times when you should use the instance variable’s accessors instead. If the accessor methods have side effects, such as retaining or releasing an object stored in an instance variable, limiting the range of a numeric variable, or performing some bookkeeping, directly accessing the variable inside a method would bypass the side effects.
`self` is also useful when you need to repeat the same functionality in more than one method. Instead of repeating the code, you can put the code in a “helper” method and then invoke the helper method (with `self` as the receiver) from the other methods.

# Overriding and Messages to super

A class can override a method defined in its superclass by providing a different implementation of the method in its `implementation` section. When the overridden method is invoked with an instance of the subclass as the receiver, it is the subclass’s implementation of the method that is executed.
As an example, imagine defining a class `AnnotatedShape` that is a subclass of `Shape`. `AnnotatedShape` draws a text annotation next to its shape. (This capability is useful for charting tasks.) `AnnotatedShape` adds an instance variable to hold the text of the annotation and it overrides some of `Shape`’s methods. The following code shows part of `AnnotatedShape`’s interface section:

```
@interface AnnotatedShape : Shape {
    NSString *annotationText;
}

- (NSRect) boundingBox;
- (void) draw;

...

@end
```

Assume `Shape` has a method `boundingBox` that returns a rectangle that just contains the shape. A smart graphics program will test this rectangle against the program’s window rectangle before trying to draw the shape. If the shape’s rectangle is outside the window rectangle, the program can save some CPU cycles and skip the shape’s drawing code. `AnnotatedShape` overrides `boundingBox` because it must return a bigger rectangle that includes the annotation.

```
1 Shape *aShape = ...
2 AnnotatedShape *anAnnotatedShape = ...
3 NSRect shapeBounds;
4 NSRect annotatedShapeBounds;
5
```