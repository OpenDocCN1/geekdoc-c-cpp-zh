```
for ( AddressCard *nextCard in book )
    if ( [[nextCard name] caseInsensitiveCompare: theName] == NSOrderedSame )
        return nextCard;
return nil;
}
```

If you put the declaration for this method in your interface file and the definition in the implementation file, you can write a test program to try your new method. Program 15.11 shows such a program, followed immediately by its output.

# Program 15.11 Test Program

```
#import "AddressBook.h"
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSString *aName = @"Julia Kochan";
    NSString *aEmail = @"jwolfe3173@aol.com";
    NSString *bName = @"Tony Ianno";
    NSString *bEmail = @"tony.lamiano@techfitness.com";
    NSString *cName = @"Steve Kochan";
    NSString *cEmail = @"stevekocham@wood.com";
    NSString *dName = @"Jamie Baker";
    NSString *dEmail = @"jbaker@wood.com";

    AddressCard *card1 = [[AddressCard alloc] init];
    AddressCard *card2 = [[AddressCard alloc] init];
    AddressCard *card3 = [[AddressCard alloc] init];
    AddressCard *card4 = [[AddressCard alloc] init];

    AddressBook *myBook = [AddressBook alloc];
    AddressCard *myCard;

    // First set up our four address cards
    [card1 setName: aName andEmail: aEmail];
    [card2 setName: aName andEmail: aEmail];
    [card3 setName: aName andEmail: aEmail];
    [card4 setName: aName andEmail: aEmail];

    myBook = [myBook initWithName: @"Linda's Address Book"];

    // Add some cards to the address book
    [myBook addCard: card1];
    [myBook addCard: card2];
```