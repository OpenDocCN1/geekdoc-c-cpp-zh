This is straightforward, as is the implementation file in Program 15.8.

# Program 15.8 Implementation File AddressCard.m

```
#import "AddressCard.h"

@implementation AddressCard

-(void) setName: (NSString *) theName
{
    name = [[NSString alloc] initWithString: theName];
}

-(void) setEmail: (NSString *) theEmail
{
    email = [[NSString alloc] initWithString: theEmail];
}

-(NSString *) name
{
    return name;
}

-(NSString *) email
{
    return email;
}

-(void) print
{
    NSLog (@"********************");
    NSLog (@"  %-1s %@", [name UTF8String]);
    NSLog (@"  %-1s %@", [email UTF8String]);
    NSLog (@"********************");
    NSLog (@"");
    NSLog (@"");
    NSLog (@"  O             O");
    NSLog (@"");
}

@end
```

You could have the setName: and setEmail: methods store the objects directly in their respective instance variables with method definitions like these:

```
-(void) setName: (NSString *) theName
{
    name = theName;
}
```