The alloc/init function in NSObject is used to construct the class A object. The number of retains is now 1.

Class B now keeps Class A's object, and Class A's object now has a retain count of two.

The item is then copied by Class C. It is now constructed as a new instance of Class A, with the same instance variables. The retain count is 1 instead of the original object's retain count. The dotted line in the diagram represents this.

Class C uses the release method to release the copied object, which causes the keep count to drop to zero and the item to be destroyed.

The keep count for the original Class A Object is two, and it must be released twice before it may be destroyed. This is accomplished using Class A and Class B release statements to set the keep count to 1 and 0, respectively. The thing is finally destroyed.

# Basic MRR Rules

+   We own whatever we make: A method that starts with “alloc,” “new,” “copy,” or “mutableCopy” is used to construct an object.

+   We may use retained to acquire ownership of an object: A received object is usually guaranteed to stay valid inside the method in which it was received. That method may also return the object to its invoker securely. Retain is used in two scenarios.

+   We use an accessor method or an init method to gain ownership of an object we wish to save as a property value.

+   To avoid the invalidation of an object as a result of another action.

+   When we no longer need something, we must give up ownership of it: A release message or an autorelease message is used to relinquish control of an item. Consequently, relinquishing ownership of an item is referred to as “releasing” an object in Cocoa parlance.

+   We must not give up ownership of something we don't own: This is a consequence of the previously mentioned policy norms.

```
#import <Foundation/Foundation.h>

@interface SampleClass : NSObject
- (void) sampleMethod;
@end
```