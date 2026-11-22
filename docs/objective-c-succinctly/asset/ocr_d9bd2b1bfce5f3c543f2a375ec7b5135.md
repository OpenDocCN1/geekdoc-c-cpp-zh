performSelector: will raise an error. Instead, you have to check if an object can respond to a selector at run time using the aptly named respondsToSelector: method. It simply returns YES or NO depending on whether the object can perform the selector:

```
SEL methodToCall = @selector(sayHello);
if ([joe respondsToSelector:methodToCall]) {
    [joe performSelector:methodToCall];
} else {
    NSLog(@"Joe doesn't know how to perform %@",
        NSStringFromSelector(methodToCall));
}
```

If your selectors are being dynamically generated (e.g., if methodToCall is selected from a list of options) or you don't have control over the target object (e.g., joe can be one of several different types of objects), it's important to run this check before trying to call performSelector:.

# Using Selectors

The whole idea behind selectors is to be able to pass around methods just like you pass around objects. This can be used, for example, to dynamically define an "action" for a Person object to execute later on in the program. For example, consider the following interface:

Included code sample: Selectors

```
@interface Person : NSObject

@property (copy) NSString *name;
@property (weak) Person *friend;
@property SEL action;

- (void)sayHello;
- (void)sayGoodbye;
- (void)coerceFriend;

@end
```

Along with the corresponding implementation:

```
#import "Person.h"

@implementation Person

@synthesize name = _name;
@synthesize friend = _friend;
@synthesize action = _action;

- (void)sayHello {
    NSLog(@"Hello, says %@.", _name);
}
```