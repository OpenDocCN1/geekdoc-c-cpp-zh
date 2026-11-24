```
-(void) print
{
    NSLog (@"---------------------------------------");
    NSLog (@"| %@", @"");
    NSLog (@"| %-31s |", [name UTF8String]);
    NSLog (@"| %-31s |", [email UTF8String]);
    NSLog (@"| %@", @"");
    NSLog (@"| %@", @"");
    NSLog (@"| %@", @"");
    NSLog (@"| %@", @"");
    NSLog (@"| O O |");
    NSLog (@"---------------------------------------");
}
@end
```

Now let's add another method to your AddressCard class. You might want to set both the name and email fields of your card with one call. To do so, add a new method, setName:andEmail:. The new method looks like this:

You also might want an initWithName:andEmail: initialization method, but we don't show that here.

Click here to view code image

```
-(void) setName: (NSString *) theName andEmail: (NSString *) theEmail
{
    self.name = theName;
    self.email = theEmail;
}
```

Recall that writing self.name = theName; is the same as writing [self setName: theName]; and therefore uses the setter method for the instance variable. Contrast that to writing name = theName; which instead bypasses the setter and assigns the argument's value directly to the instance variable.

By relying on the synthesized setter methods to set the appropriate instance variables (instead of setting them directly inside the method yourself), you add a level of abstraction and, therefore, make the program slightly more independent of its internal data structures. You also take advantage of the synthesized property's attributes, which, in this case, copy instead of assign the value to the instance variable.

Program 15.11 tests your new method.

# Program 15.11 Test Program

Click here to view code image

```
#import "AddressCard.h"
int main (int argc, char * argv[])
```