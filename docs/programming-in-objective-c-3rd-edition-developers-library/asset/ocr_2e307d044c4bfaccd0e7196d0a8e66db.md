```
int main (int argc, char *argv[])
{
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];
    NSMutableString *myStr = [NSMutableString stringWithString: @"A string"];
    ClassA *myA = [[ClassA alloc] init];

    NSLog (@"myStr retain count: %lx", [myStr retainCount]);

    [myA setStr: myStr];
    NSLog (@"myStr retain count: %lx", [myStr retainCount]);
    NSLog (@"myStr retain count: %lx", [myStr retainCount]);

    [myA release];
    [pool drain];

    return 0;
}
```

# Program 17.3 Output

myStr retain count: 1
myStr retain count: 1

The program simply allocates a ClassA object called myA and then invokes the setter method to set it to the NSString object specified by myStr. The reference count for myStr is 1 both before and after the setStr: method is invoked, as you would expect, because the method simply stores the value of its argument in its instance variable str. Once again, however, if the program released myStr after calling the setStr: method, the value stored inside the str instance variable would become invalid because its reference count would be decremented to 0 and the memory space occupied by the object references would be deallocated.

This happens in Program 17.3 when the autorelease pool is released. Even though we didn’t add it to that pool explicitly ourselves, when we created the string object myStr using the stringWithString: method, that method added it to the autorelease pool. When the pool is drained, myStr was released. Any attempt to access it after the pool was drained would therefore be invalid.

Program 17.4 makes a change to the setStr: method to retain the value of str. This protects you from someone else later releasing the object str references.

# Program 17.4

```
// Retaining objects

#import <Foundation/Foundation.h>

@interface ClassA: NSObject
{
    NSString *str;
}

- (void) setStr: (NSString *) s;
- (NSString *) str;
@end
```