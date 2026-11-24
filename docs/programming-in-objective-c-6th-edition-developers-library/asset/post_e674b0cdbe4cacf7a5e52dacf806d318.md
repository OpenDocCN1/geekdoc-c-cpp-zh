
## Program 15.12 AddressBook.h Interface File

Click here to view code image

```objectivec
#import <Foundation/Foundation.h>
#import "AddressCard.h"

@interface AddressBook: NSObject

@property (nonatomic, copy) NSString *bookName;
@property (nonatomic, strong) NSMutableArray *book;

-(instancetype) initWithName: (NSString *) name;
-(void) addCard: (AddressCard *) theCard;
-(NSUInteger) entries;
-(void) list;

@end
```

The strong attribute for a property says to make an additional reference to the object whenever the setter method is used. This influences the life span of the object. Chapter 17, “Memory Management and Automatic Reference Counting,” describes it in greater detail.

The initWithName: method sets up the initial array to hold the address cards and store the name of the book, whereas the addCard: method adds an AddressCard to the book. The entries method reports the number of address cards in your book, and the list method gives a concise listing of its entire contents. Program 15.12 shows the implementation file for your AddressBook class.

## Program 15.12 AddressBook.m Implementation File

Click here to view code image

```objectivec
#import "AddressBook.h"

@implementation AddressBook

@synthesize bookName, book;

// set up the AddressBook's name and an empty book
-(instancetype) initWithName: (NSString *) name
{
    self = [super init];

    if (self) {
        bookName = [NSString stringWithString: name];
        book = [NSMutableArray array];
    }

    return self;
}

-(instancetype) init
{
    return [self initWithName: @"NoName"];
}

- (void) addCard: (AddressCard *) theCard
{
    [book addObject: theCard];
}

- (NSUInteger) entries
{
    return [book count];
}

- (void) list
{
    NSLog(@"===== Contents of: %@ =====", bookName);
    for ( AddressCard *theCard in book )
        NSLog(@"%-20s %-32s", [theCard.name UTF8String],
            [theCard.email UTF8String]);
    NSLog(@"=====================================================");
}
@end
```

The `initWithName:` method first calls the `init` method for the superclass to perform its initialization. Next, it makes a copy of the string passed in as the argument to the method and stores it in the `bookName` instance variable. This is followed by the creation of an empty `NSMutableArray` object that we assign to `book`.

You defined `initWithName:` to return an `instancetype` object, instead of an `AddressBook` object, (or `id`) one. If `AddressBook` is subclassed, the receiver to the `initWithName:` message (and therefore the return value) is not an `AddressBook` object; its type is that of the subclass. When the compiler sees `instancetype` as the return type, it knows that the class of the object being returned will be that of the object being sent the message. It doesn't actually affect the execution of the application at all, but does give the compiler more clues that help it to flag potential problems in your program.

We override the `init` method here to make sure that if someone does an `alloc` followed by an `init` that they still get the address book set up okay, albeit with a default name of `NoName`. So here, the `initWithName:` method is our designated initializer, and we want to make sure that `init` uses it.

The `addCard:` method takes the `AddressCard` object given as its argument and adds it to the address book.

The `count` method gives the number of elements in an array. The `entries` method uses this to return the number of address cards stored in the address book.

## Fast Enumeration

The `list` method's `for` loop shows a construct you haven't seen before:

Click here to view code image

```objectivec
for ( AddressCard *theCard in book )
    NSLog(@"%-20s %-32s", [theCard.name UTF8String],
        [theCard.email UTF8String]);
```

This uses a technique known as *fast enumeration* to sequence through each element of the `book` array. The syntax is simple enough: You define a variable that will hold each element in the array in turn (`AddressCard` *`theCard`). You follow that with the keyword `in`, and then you list the name of the array. When the `for` loop executes, it assigns the first element in the array to the specified variable and then executes the body of the loop. Then it assigns the second element in the array to the variable and again executes the body of the loop. This continues in sequence until all elements of the array have been assigned to the variable and the body of the loop executed for each such element.

Note that if `theCard` had been previously defined as an `AddressCard` object, the `for` loop would more simply become this:

```objectivec
for ( theCard in book )
...
```

Program 15.12 is a test program for your new `AddressBook` class.

## Program 15.12 Test Program

Click here to view code image

```objectivec
#import "AddressBook.h"

int main (int argc, char * argv[])
{
@autoreleasepool {
    NSString *aName = @"Julia Kochan";
    NSString *aEmail = @"jewls337@axlc.com";
    NSString *bName = @"Tony Iannino";
    NSString *bEmail = @"tony.iannino@techfitness.com";
    NSString *cName = @"Stephen Kochan";
    NSString *cEmail = @"steve@classroomM.com";
    NSString *dName = @"Jamie Baker";
    NSString *dEmail = @"jbaker@classroomM.com";

    AddressCard *card1 = [[AddressCard alloc] init];
    AddressCard *card2 = [[AddressCard alloc] init];
    AddressCard *card3 = [[AddressCard alloc] init];
    AddressCard *card4 = [[AddressCard alloc] init];

    // Set up a new address book

    AddressBook *myBook = [[AddressBook alloc]
    initWithName: @"Linda's Address Book"];

    NSLog (@"Entries in address book after creation: %li",
    [myBook entries]);

    // Now set up four address cards

    [card1 setName: aName andEmail: aEmail];
    [card2 setName: bName andEmail: bEmail];
    [card3 setName: cName andEmail: cEmail];
    [card4 setName: dName andEmail: dEmail];

// Add the cards to the address book

[myBook addCard: card1];
[myBook addCard: card2];
[myBook addCard: card3];
[myBook addCard: card4];

NSLog (@"Entries in address book after adding cards: %li",
      [myBook entries]);

// List all the entries in the book now
[myBook list];
}
return 0;
}
```

## Program 15.12 Output

Click here to view code image

```
Entries in address book after creation: 0
Entries in address book after adding cards: 4

----- Contents of: Linda's Address Book -----
Julia Kochan             jewls337@axlc.com
Tony Iannino             tony.iannino@techfitness.com
Stephen Kochan           steve@classroomM.com
Jamie Baker              jbaker@classroomM.com
--------------------------------------------------------------------------------
```

The program creates a new address book called Linda's Address Book and then sets up four address cards. The four cards are then added to the address book using the addCard: method, and the list method is used to list and verify the contents of the address book.

There's another useful method for quickly sequencing through the elements in an array called enumerateObjectsUsingBlock. Similar to fast enumeration, each element in the array is passed into the block that you supply as an argument to the method. In addition, the block gets passed the object's index number in the enumerated array, and a pointer (see Chapter 13) to a BOOL variable that you can use to stop execution of the enumeration.

Here's the list method from the previous program example rewritten using this new method:

Click here to view code image

```objectivec
- (void) list
{
    NSLog (@"----- Contents of: %@ -----", bookName);

    [self enumerateObjectsUsingBlock:
        ^(AddressCard *theCard, NSUInteger idx, BOOL *stop) {
            NSLog (@"%-20s  %-32s", [theCard.name UTF8String],
                   [theCard.email UTF8String]);
        }
    ];
    NSLog (@"--------------------------------------------------------------------------------");
}
```

Don't worry if the syntax of the method is intimidating, because it is! For each `AddressCard` in the `AddressBook`, the block is executed, passing in the card, its index number in the array, and a pointer that we can use to stop enumeration. Here we just ignore that last argument (as well as the index number) since we want to list each entry in our address book.

## Looking Up Someone in the Address Book

When you have a large address book, you don't want to list its complete contents each time you want to look up someone. Therefore, adding a method to do that for you makes sense. Let's call the method `lookup:` and have it take as its argument the name to locate. The method searches the address book for a match (ignoring case) and returns the matching entry, if found. If the name does not appear in the phone book, you have it return `nil`.

Here's our new `lookup:` method:

Click here to view code image

```objectivec
// lookup address card by name -- assumes an exact match
- (AddressCard *) lookup: (NSString *) theName
{
    for ( AddressCard *nextCard in book )
        if ( [nextCard.name caseInsensitiveCompare: theName] == NSOrderedSame )
            return nextCard;
    return nil;
}
```

If you put the declaration for this method in your interface file and the definition in the implementation file, you can write a test program to try your new method. Program 15.13 shows such a program, followed immediately by its output.

## Program 15.13 Test Program

Click here to view code image

```objectivec
#import "AddressBook.h"
int main (int argc, char * argv[])
{
@autoreleasepool {
    NSString *aName = @"Julia Kochan";
    NSString *aEmail = @"jewls337@aolcc.com";
    NSString *bName = @"Tony Iannino";
    NSString *bEmail = @"tony.iannino@techfitness.com";
    NSString *cName = @"Stephen Kochan";
    NSString *cEmail = @"steve@classroomM.com";
    NSString *dName = @"Jamie Baker";
    NSString *dEmail = @"jbaker@classroomM.com";
    AddressCard *card1 = [[AddressCard alloc] init];
    AddressCard *card2 = [[AddressCard alloc] init];
    AddressCard *card3 = [[AddressCard alloc] init];
    AddressCard *card4 = [[AddressCard alloc] init];
}
```
