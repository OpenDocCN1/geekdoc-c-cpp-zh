We saw how the delegate methods are called and performed in the preceding example. It begins with startAction, and after the process is finished, the delegate method processCompleted is called to notify the action is finished.
We shall never have a program developed without a delegate in any iOS or Mac app. As a result, we must understand how delegates are used. To minimize memory leaks, delegate objects should utilize the unsafe_unretained property type.

# DYNAMIC BINDING IN OBJECTIVE-C

Dynamic binding decides which method to call at runtime rather than compile time. Late binding is another term for dynamic binding. All methods in Objective-C are dynamically resolved at runtime. Both methods namely the selector and the receiving object decide the specific code run.
Polymorphism is enabled through dynamic binding. Consider the following set of objects: Rectangle and Square. A printArea method is implemented differently for each object.
The exact code that should be performed by the expression [anObject printArea] is decided at runtime in the following code snippet. The runtime system uses selector for the method run to find the proper method in whatever class anObject turns out to be.
Let's look at some basic code that demonstrates dynamic binding.

```
#import <Foundation/Foundation.h>

@interface Square:NSObject {
    float area;
}

- (void)calculateAreaOfSide: (CGFloat)side;
- (void)printArea;
@end

@implementation Square
- (void)calculateAreaOfSide: (CGFloat)side {
    area = side * side;
}

- (void)printArea {
    NSLog(@"The Area of square is %f",area);
}
```