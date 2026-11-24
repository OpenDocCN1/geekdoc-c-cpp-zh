# # An Autorelease Example

Let's take a look at one last program example in this chapter to ensure that you really understand how reference counting, retaining, and releasing/autoreleasing objects work. Examine Program 17.6, which defines a dummy class called Foo with one instance variable and only inherited methods.

# ## Program 17.6

```
#import <Foundation/NSObject.h>
#import <Foundation/NSAutoreleasePool.h>

@interface Foo: NSObject
{
 int x;
}
@end

@implementation Foo
@end

int main (int argc, char *argv[])
{
 NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
 Foo *myFoo = [ [Foo alloc] init];

 NSLog (@"myFoo retain count = %x", [myFoo retainCount]);

 [pool drain];
 NSLog (@"after pool drain = %x", [myFoo retainCount]);

 pool = [[NSAutoreleasePool alloc] init];
 [myFoo autorelease];
 NSLog (@"after autorelease = %x", [myFoo retainCount]);

 [myFoo retain];
 NSLog (@"after retain = %x", [myFoo retainCount]);

 [pool drain];
 NSLog (@"after second pool drain = %x", [myFoo retainCount]);

 [myFoo release];
 return 0;
}
```

# ## Program 17.6 Output

myFoo retain count = 1