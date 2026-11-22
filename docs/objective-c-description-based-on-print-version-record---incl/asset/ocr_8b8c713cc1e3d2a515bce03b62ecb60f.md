```
#import <Foundation/Foundation.h>
#import <stdio.h>

@interface Friend: NSObject
{
    NSString *firstName;
    NSString *lastName;
}

-(First*) initWithName: (NSString*)
    first lastName: (NSString*) last;
-(void) setName: (NSString*) first
    lastName: (NSString*) last;
-(void) setFirst: (NSString*) first;
-(void) setLast: (NSString*) last;
-(void) print;
@end

@implementation Friend
-(First*) initWithName: (NSString*)
    first lastName: (NSString*) last
{
    self = [super init];

    if (self) {
        [self setName: first lastName: last];
    }

    return self;
}

-(void) setName: (NSString*) first
    lastName: (NSString*) last
{
    [self setFirst: first];
    [self setLast: last];
}

-(void) setFirst: (NSString*) first
{
    [first retain];
    [firstName release];
    firstName = first;
}
```

# Deallocating Memory Yourself: Performing Deallocation

This task completes the examples illustrating how to release internal memory for custom objects. Here, you actually release the internally stored objects when the whole object is deallocated.

# To deallocate internal memory:

+   1. Open friends.m.
+   2. Add the code to release the internal strings when the complete Friend object is deallocated (Listing 10.19).

continues on next page

Listing 10.19 Editing friends.m.