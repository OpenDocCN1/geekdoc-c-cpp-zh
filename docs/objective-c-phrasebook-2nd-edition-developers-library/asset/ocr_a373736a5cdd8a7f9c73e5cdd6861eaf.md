# Adding Methods to a Class

```
@interface NSObject (Logging)
-(void)log;
@end

@implementation NSObject (Logging)
-(void)log
{
    NSLog(@"%@", self);
}
@end
```

From: logging.m

One of the biggest differences between Objective-C and a language such as C++ or Java is the idea of *categories*. These were present in Smalltalk, but as a way of grouping methods together for documentation. In Objective-C, they allow you to add methods to a class, even if you don't have access to the source code.

Category definitions are similar in structure to class definitions. A category cannot change the instance variables of a class, nor its superclass, so these parts of the `@interface` directive are omitted. A category name is added in brackets after the class name. In the preceding code, you can see a simple category interface and implementation that adds a `-log` method to `NSObject`. You can then send a `-log` message to any object and have it dumped to the console.

Note that both the interface and implementation of the category are optional. In the next section, we’ll look at why specifying a category interface