
## 352 Chapter 15 Numbers, Strings, and Collections

![](img/baa6a987bf81f56f303131b940ee64a8_362_0.png)

Your AddressCard class seems to be working okay. What if you wanted to work with a lot of AddressCards? It would make sense to collect them together, which is exactly what you'll do by defining a new class called AddressBook. The AddressBook class will store the name of an address book and a collection of AddressCards, which you'll store in an array object. To start, you'll have the ability to create a new address book, add new address cards to it, find out how many entries are in it, and list its contents. Later, you'll want to be able to search the address book, remove entries, possibly edit existing entries, sort it, or even make a copy of its contents.

Let's get started with a simple interface file (see Program 15.10).

## Program 15.10 AddressBook.h Interface File

```
#import <Foundation/NSArray.h>
#import "AddressCard.h"

@interface AddressBook: NSObject
{
    NSString        *bookName;
    NSMutableArray  *book;
}

-(id) initWithName: (NSString *) name;
-(void) addCard: (AddressCard *) theCard;
-(int) entries;
-(void) list;
-(void) dealloc;
@end
```

The initWithName: method sets up the initial array to hold the address cards and store the name of the book, whereas the addCard: method adds an AddressCard to the book. The entries method reports the number of address cards in your book, and the list: method gives a concise listing of its entire contents. Program 15.10 shows the implementation file for your addressbook class.

## Program 15.10 AddressBook.m Implementation File

```
#import "AddressBook.h"

@implementation AddressBook;

// set up the AddressBook's name and an empty book
-(id) initWithName: (NSString *) name
{
  self = [super init];

  if (self) {
    bookName = [[NSString alloc] initWithString: name];
    book = [[NSMutableArray alloc] init];
  }

  return self;
}

-(void) addCard: (AddressCard *) theCard
{
  [book addObject: theCard];
}

-(int) entries
{
  return [book count];
}

-(void) list
{
  NSLog(@"=========== Contents of: %@ ===========", bookName);

  for ( AddressCard *theCard in book )
    NSLog(@"%-20s %-12s", [theCard.name UTF8String],
          [theCard.email UTF8String]);

  NSLog(@"============================================");
}

-(void) dealloc
{
  [bookName release];
  [book release];
  [super dealloc];
}

@end
```

The initWithName: method first calls the init method for the superclass to perform its initialization. Next, it creates a string object (using alloc so it owns it) and sets it to the name of the address book passed in as name. This is followed by the allocation and initialization of an empty mutable array that is stored in the instance variable book.

You defined initWithName: to return an id object, instead of an AddressBook one. If AddressBook is subclassed, the argument to initWithName: isn't an AddressBook object; its type is that of the subclass. For that reason, you define the return type as a generic object type.

Notice also that in initWithName:, you take ownership of the bookName and book instance variables by using alloc. For example, if you created the array for book using the NSMutableArray array method, as in

```
book = [NSMutableArray array];
```

you would still not be the owner of the book array; NSMutableArray would own it. Thus, you wouldn't be able to release its memory when you freed up the memory for an AddressBook object.

The addCard: method takes the AddressCard object given as its argument and adds it to the address book.

The count method gives the number of elements in an array. The entries method uses this to return the number of address cards stored in the address book.

## Fast Enumeration

The list method's for loop shows a construct you haven't seen before:

```
for ( AddressCard *theCard in book )
    NSLog(@"%@ - %@", [theCard.name UTF8String], [theCard.email UTF8String]);
```

This uses technique known as fast enumeration to sequence through each element of the address book. The syntax is simple enough. You define a variable that will hold each element in the array in turn (AddressCard *theCard). You follow that with the keyword in, and then you list the name of the array. When the for loop executes, it assigns the first element in the array to the specified variable and then executes the body of the loop. Then it assigns the second element in the array to the variable and executes the body of the loop. This continues in sequence until all elements of the array have been assigned to the variable and the body of the loop has executed each time.

Note that if theCard had been previously defined as an AddressCard object, the for loop would more simply become this:

```
for ( theCard in book )
    ...
```

Program 15.10 is a test program for your new AddressBook class.

## Program 15.10 Test Program

```
#import "AddressBook.h"
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSString *aName = @"Julia Kochan";
    NSString *aEmail = @"julia@thirdfloor.com";
    NSString *bName = @"Tony Iannino";
    NSString *bEmail = @"tony.iannino@techfitness.com";
    NSString *cName = @"Stephen Kochan";
    NSString *cEmail = @"steve@classroomM.com";
    NSString *dName = @"Julie Baker";
    NSString *dEmail = @"jbaker@kochan-wood.com";
    NSString *eName = @"Julie Baker";
    NSString *eEmail = @"jbaker@kochan-wood.com";

    AddressCard *card1 = [[AddressCard alloc] init];
    AddressCard *card2 = [[AddressCard alloc] init];
    AddressCard *card3 = [[AddressCard alloc] init];
    AddressCard *card4 = [[AddressCard alloc] init];
    AddressCard *card5 = [[AddressCard alloc] init];

    AddressBook *myBook = [[AddressBook alloc] init];

    // First set up four address cards
    [card1 setName: aName andEmail: aEmail];
    [card2 setName: bName andEmail: bEmail];
    [card3 setName: cName andEmail: cEmail];
    [card4 setName: dName andEmail: dEmail];

    // Now initialize the address book
    myBook = [myBook initWithName: @"Linda's Address Book"];
    NSLog (@"Entries in address book after creation: %i",
           [myBook entries]);

    // Add some cards to the address book
    [myBook addCard: card1];
    [myBook addCard: card2];
    [myBook addCard: card3];
    [myBook addCard: card4];
    NSLog (@"Entries in address book after adding cards: %i",
           [myBook entries]);

    // List all the entries in the book now
    [myBook list];

    [card1 release];
    [card2 release];
    [card3 release];
    [card4 release];
    [myBook release];
    [pool drain];

    return 0;
}
```

## Program 15.10 Output

```
Entries in address book after creation: 0
Entries in address book after adding cards: 4

================= Contents of: Linda's Address Book =================
Julia Kochan                jewell337@aol.com
Tony Iannino                tony_iannis@techfitness.com
Stephen Kochan              steve@kochan-wood.com
Mike Baker                  mikesbaker@wood.com
===================================================================
```

The program sets up four address cards and then creates a new address book called Linda's Address Book. The four cards are then added to the address book using the addCard: method, and the list method is used to list the contents and verify the contents of the address book.

## Looking Up Someone in the Address Book

When you have a large address book, you don't want to list its complete contents each time you want to look up someone. Therefore, adding a method to do that for you makes sense. Let's call the method lookup:, and have it take as its argument the name to locate. The method will search the address book for a match (ignoring case) and return the matching entry, if found. If the name does not appear in the phone book, you'll have it return nil.

Here's the new lookup: method:

```
// lookup address card by name – assumes an exact match
- (AddressCard *) lookup: (NSString *) theName
{
```
