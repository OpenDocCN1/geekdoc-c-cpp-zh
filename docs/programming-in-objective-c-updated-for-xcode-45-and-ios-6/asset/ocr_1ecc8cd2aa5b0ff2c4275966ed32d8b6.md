# Program 17.4 Output

```
mystr retain count: 1
mystr retain count: 2
mystr retain count: 1
```

You can see that the reference count for myStr is bumped to 2 after the setStr:
method is invoked, so this particular problem has been solved. Subsequently releasing
myStr in the program makes its reference through the instance variable still valid because
its reference count is still 1.

Because you allocated myA in the program using alloc, you are still responsible for re-
leasing it yourself. Instead of having to worry about releasing it yourself, you could have
added it to the autorelease pool by sending it an autorelease message:

```
[myA autorelease];
```

You can do this immediately after the object is allocated, if you want. Remember,
adding an object to the autorelease pool doesn't release it or invalidate it; it just marks it
for later release. You can continue to use the object until it is deallocated, which happens
when the pool is released if the reference count of the object becomes 0 at that time.

You are still left with some potential problems that you might have spotted. Your
setStr: method does its job of retaining the string object it gets as its argument, but
when does that string object get released? Also, what about the old value of the instance
variable str that you are overwriting? Shouldn't you release its value to free up its mem-
ory? Program 17.5 provides a solution to this problem.

# Program 17.5

```
// Introduction to reference counting

#import <Foundation/NSObject.h>
#import <Foundation/NSAutoreleasePool.h>
#import <Foundation/NSString.h>
#import <Foundation/NSArray.h>

@interface ClassA: NSObject
{
    NSString *str;
}

-(void) setStr: (NSString *) s;
-(NSString *) str;
-(void) dealloc;
@end

@implementation ClassA
-(void) setStr: (NSString *) a
{

```