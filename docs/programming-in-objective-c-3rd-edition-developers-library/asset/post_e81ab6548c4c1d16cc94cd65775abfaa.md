
```objective-c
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

## Program 17.3 Output

myStr retain count: 1
myStr retain count: 1

The program simply allocates a ClassA object called myA and then invokes the setter method to set it to the NSString object specified by myStr. The reference count for myStr is 1 both before and after the setStr: method is invoked, as you would expect, because the method simply stores the value of its argument in its instance variable str. Once again, however, if the program released myStr after calling the setStr: method, the value stored inside the str instance variable would become invalid because its reference count would be decremented to 0 and the memory space occupied by the object references would be deallocated.

This happens in Program 17.3 when the autorelease pool is released. Even though we didn’t add it to that pool explicitly ourselves, when we created the string object myStr using the stringWithString: method, that method added it to the autorelease pool. When the pool is drained, myStr was released. Any attempt to access it after the pool was drained would therefore be invalid.

Program 17.4 makes a change to the setStr: method to retain the value of str. This protects you from someone else later releasing the object str references.

## Program 17.4

```objective-c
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

```objective-c
@implementation ClassA
- (void) setStr: (NSString *) s
{
    str = s;
    [str retain];
}

- (NSString *) str
{
    return str;
}

@end

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSMutableString *myStr = [NSMutableString stringWithString: @"A string"];
    ClassA *myA = [[ClassA alloc] init];

    NSLog (@"myStr retain count: %lx", [myStr retainCount]);

    [myA setStr: myStr];
    NSLog (@"myStr retain count: %lx", [myStr retainCount]);

    [myStr release];
    NSLog (@"myStr retain count: %lx", [myStr retainCount]);

    [pool drain];
    return 0;
}
```

## Program 17.4 Output

```
myStr retain count: 1
myStr retain count: 2
myStr retain count: 1
```

You can see that the reference count for myStr is bumped to 2 after the setStr: method is invoked, so this particular problem has been solved. Subsequently releasing myStr in the program makes its reference through the instance variable still valid because its reference count is still 1.

Because you allocated myStr in the program using alloc, you are still responsible for releasing it yourself. Instead of having to worry about releasing it yourself, you could have added it to the autorelease pool by sending it an autorelease message:

```objective-c
[myA autorelease];
```

You can do this immediately after the object is allocated, if you want. Remember, adding an object to the autorelease pool doesn't release it or invalidate it; it just marks it for later release. You can continue to use the object until it is deallocated, which happens when the pool is drained if the reference count of the object becomes 0 at that time.

You are still left with some potential problems that you might have spotted. Your setStr: method does its job of retaining the string object it gets as its argument, but when does that string object get released? Also, what about the old value of the instance variable str that you are overwriting? Shouldn’t you release its value to free up its memory? Program 17.5 provides a solution to this problem.

## Program 17.5

```objective-c
// Import to reference counting

#import <Foundation/Foundation.h>

@interface ClassA: NSObject
{
    NSString *str;
}

-(void) setStr: (NSString *) s;
-(NSString *) str;
-(void) dealloc;
@end

@implementation ClassA
-(void) setStr: (NSString *) s
{
    // free up old object since we’re done with it
    [str autorelease];

    // retain argument in case someone else releases it
    str = [s retain];
}

-(NSString *) str
{
    return str;
}

-(void) dealloc {
    NSLog (@"ClassA dealloc");
    [str release];
    [super dealloc];
}
@end

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSMutableString *myStr =
        [NSMutableString stringWithString: @"A string"];
    ClassA *myA = [[ClassA alloc] init];

    NSLog (@"myStr retain count: %x", [myStr retainCount]);
    [myA autorelease];
```

```objective-c
[myA setStr: myStr];
NSLog (@"myStr retain count: %x", [myStr retainCount]);

[pool drain];
return 0;
}
```

## Program 17.5 Output

```
myStr retain count: 1
myStr retain count: 2
ClassA dealloc
```

The setStr: method first takes whatever is currently stored in the str instance variable and autoreleases it. That is, it makes it available for later release. This is important if the method might be called many times throughout the execution of a program to set the same instance variable to different values. Each time a new value is stored, the old value should be marked for release. After the old value is autoreleased, the new one is retained and stored in the str field. The message expression

```objective-c
str = [s retain];
```

takes advantage of the fact that the retain method returns its receiver.

The dealloc method is not new; you encountered it in Chapter 15, “Numbers, Strings, and Collections,” with your AddressBook and AddressCard classes. Overriding dealloc provides a tidy way for you to dispose of the last object your str instance variable references when its memory is to be released (that is, when its reference count becomes 0). In such a case, the system calls the dealloc method, which is inherited from NSObject. In the case of objects you retain, allocate with alloc, or copy (with one of the copy methods discussed in the next chapter) inside your methods, you might need to override dealloc so that you get a chance to free them up. The statements

```objective-c
[str release];
[super dealloc];
```

first release the str instance variable and then call the parent’s dealloc method to finish the job.

The NSLog call was placed inside the dealloc method to display a message when it is called. We did this just to verify that the ClassA object is deallocated properly when the autorelease pool is released.

You might have spotted one last pitfall with the setter method setStr:. Take another look at Program 17.5. Suppose that one or more characters in myStr were changed after invoking setStr. Changes to the string referenced by myStr would also affect the string referenced by the instance variable because they reference the same object. Reread that last sentence to make sure you understand that point. Also realize that setting myStr to a completely new string object does not cause this problem. The problem occurs only if one or more characters of the string are modified in some way.

The solution to this particular problem is to make a new copy of the string inside the setter if you want to protect it and make it completely independent of the setter's argument. This is why you chose to make a copy of the name and email members in the setName: and setEmail: AddressCard methods in Chapter 15.

## An Autorelease Example

Let's take a look at one last program example in this chapter to ensure that you really understand how reference counting, retaining, and releasing/autoreleasing objects work. Examine Program 17.6, which defines a dummy class called Foo with one instance variable and only inherited methods.

## Program 17.6

```objective-c
#import <Foundation/Foundation.h>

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
    Foo *myFoo = [[Foo alloc] init];

    NSLog (@"myFoo retain count = %lx",
        (unsigned long) [myFoo retainCount]);

    [pool drain];
    NSLog (@"after pool drain = %lx", (unsigned long) [myFoo retainCount]);

    pool = [[NSAutoreleasePool alloc] init];
    [myFoo autorelease];
    NSLog (@"after autorelease = %lx",
        (unsigned long) [myFoo retainCount]);

    [myFoo retain];
    NSLog (@"after retain = %lx", (unsigned long) [myFoo retainCount]);

    [pool drain];
    NSLog (@"after second pool drain = %lx",
        (unsigned long) [myFoo retainCount]);
```
