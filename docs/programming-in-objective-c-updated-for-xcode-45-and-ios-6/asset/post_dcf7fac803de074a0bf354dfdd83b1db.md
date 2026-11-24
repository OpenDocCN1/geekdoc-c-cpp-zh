
This is straightforward, as is the implementation file in Program 15.8.

### Program 15.8 Implementation File AddressCard.m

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
    NSLog (@"  %-31s %@", [name UTF8String]);
    NSLog (@"  %-31s %@", [email UTF8String]);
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

```
- (void) setEmail: (NSString *) theEmail
{
    email = theEmail;
}
```

But the AddressCard object would not own its member objects. We talked about the motivation for an object to take ownership with respect to the Rectangle class owning its origin object in Chapter 8, “Inheritance.”

Defining the two methods in the following way would also be an incorrect approach because the AddressCard methods would still not own their name and email objects— NSString would own them:

```
- (void) setName: (NSString *) theName
{
    name = [NSString stringWithString: theName];
}
```

```
- (void) setEmail: (NSString *) theEmail
{
    email = [NSString stringWithString: theEmail];
}
```

Returning to Program 15.8, the print method tries to present the user with a nice display of an address card in a format resembling a Rolodex card (remember those?). The %-31s format specifier to NSLog to display a UTF8 C-string within a field width of 31 characters, left-justified. This ensures that the right edges of your address card line up in the output. It’s used in this example strictly for cosmetic reasons.

With your AddressCard class in hand, you can write a test program to create an address card, set its values, and display it (see Program 15.8).

### Program 15.8 Test Program

```
#import "AddressCard.h"
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char *argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSString *aName = @"Julia Kochan";
    NSString *aEmail = @"jlewis377@mac.com";
    AddressCard *card1 = [[AddressCard alloc] init];
```

### Chapter 15 Numbers, Strings, and Collections

```
[card1 setName: aName];
[card1 setEmail: aEmail];

[card1 print];

[card1 release];
[pool drain];
return 0;
}
```

### Program 15.8 Output

![](img/baa6a987bf81f56f303131b940ee64a8_358_0.png)

In this program, the line
[card1 release];
is used to release the memory your address card uses. You should realize from previous discussions that releasing an AddressCard object this way does not also release the memory you allocated for its name and email members. To make the AddressCard leak free, you need to override the dealloc method to release these members whenever the memory for an AddressCard object is released.

This is the dealloc method for your AddressCard class:

```
-(void) dealloc
{
    [name release];
    [email release];
    [super dealloc];
}
```

The dealloc method must release its own instance variables before using super to destroy the object itself! That's because an object is no longer valid after it has been deallocated.

To make your AddressCard leak free, you must also modify your setName: and setEmail: methods to release the memory used by the objects stored in their respective instance variables. If someone changes the name on a card, you need to release the memory that the old name takes up before you replace it with the new one. Similarly, for the email address, you must release the memory it uses before you replace it with the new one.

These are the new setName: and setEmail: methods that ensure that we have a class that handles memory management properly:

```
- (void) setName: (NSString *) theName
{
    [name release];
    name = [[NSString alloc] initWithString: theName];
}
```

```
- (void) setEmail: (NSString *) theEmail
{
    [email release];
    email = [[NSString alloc] initWithString: theEmail];
}
```

You can send a message to a nil object; therefore, the message expressions

- [name release];
- and
- [email release];

are okay even if name or email have not been previously set.

### Synthesized AddressCard Methods

Now that we've discussed the correct way to write the accessor methods setName: and setEmail:, and you understand the important principles, we can go back and let the system generate the accessor methods for you. Consider the second version of the AddressCard interface file:

```
#import <Foundation/NSObject.h>
#import <Foundation/NSString.h>

@interface AddressCard: NSObject
{
    NSString    *name,
                *email;
}
```

```
@property (copy, nonatomic) NSString *name, *email;

- (void) print;

end
```

The line

```
@property (copy, nonatomic) NSString *name, *email;
```

lists the attributes copy and nonatomic for the properties. The copy attribute says to make a copy of the instance variable in its setter method, as you did in the version you wrote. The default action is not to make a copy, but instead perform a simple assignment (that's the default attribute assign), an incorrect approach that we recently discussed. The nonatomic attribute specifies that the getter method should not retain or autorelease the instance variable before returning its value. Chapter 18 discusses this topic in greater detail. Program 15.9 is the new AddressCard implementation file that specifies that the accessor methods are synthesized.

### Program 15.9 Implementation File AddressCard.m with Synthesized Methods

```
#import "AddressCard.h"
@implementation AddressCard
@synthesize name, email;
-(void) print
{
    NSLog (@".......................");
    NSLog (@"");
    NSLog (@" %-2s %@", [name UTF8String]);
    NSLog (@" %-2s %@", [email UTF8String]);
    NSLog (@"");
    NSLog (@" %-2s %@", @"Name:", name);
    NSLog (@" %-2s %@", @"Email:", email);
    NSLog (@"");
    NSLog (@" %-2s %@", @" ", @" ");
    NSLog (@".......................");
}
@end
```

We leave it as an exercise to you to verify that the new AddressCard definition with its synthesized accessor methods works with the test program shown in Program 15.9.

Now let's add another method to your AddressCard class. You might want to set both the name and email fields of your card with one call. To do so, add a new method, setName:andEmail:. The new method looks like this:

```
-(void) setName: (NSString *) theName andEmail: (NSString *) theEmail
{
    self.name = theName;
    self.email = theEmail;
}
```

- You also might want an initWithName:andEmail: initialization method, but we don't show that here.

By relying on the synthesized setter methods to set the appropriate instance variables (instead of setting them directly inside the method yourself), you add a level of abstraction and, therefore, make the program slightly more independent of its internal data structures. You also take advantage of the synthesized method's properties, which in this case, copy instead of assign the value to the instance variable. Program 15.9 tests your new method.

### Program 15.9 Test Program

```
#import <Foundation/Foundation.h>
#import "AddressCard.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];

    NSString *aName = @"Julia Kochan";
    NSString *aEmail = @"jwk337@axlc.com";
    NSString *aMail = @"Tony Iommi";
    NSString *aWeb = @"www.tonyiommi@techfitness.com";

    AddressCard *card1 = [[AddressCard alloc] init];
    AddressCard *card2 = [[AddressCard alloc] init];

    [card1 setName: aName andEmail: aEmail];
    [card2 setName: aName andEmail: bEmail];

    [card1 print];
    [card2 print];
    [card1 release];
    [card2 release];
    [pool drain];

    return 0;
}
```

### Program 15.9 Output

```
Julia Kochan
jwk337@axlc.com

0   0
```
