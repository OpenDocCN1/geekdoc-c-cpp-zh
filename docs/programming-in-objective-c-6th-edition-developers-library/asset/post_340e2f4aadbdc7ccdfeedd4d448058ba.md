
```objectivec
case '+':
    result = [operand1 add: operand2];
    break;
case '-':
    result = [operand1 subtract: operand2];
    break;
case '*':
    result = [operand1 multiply: operand2];
    break;
case '/':
    result = [operand1 divide: operand2];
    break;
}

accumulator.numerator = result.numerator;
accumulator.denominator = result.denominator;

return accumulator;
}

@end

#import <Foundation/Foundation.h>

@interface AddressCard : NSObject <NSCopying, NSCoding>

@property (nonatomic, copy) NSString *name, *email;

- (void) setName: (NSString *) theName andEmail: (NSString *) theEmail;
- (void) assignName: (NSString *) theName andEmail: (NSString *) theEmail;
-(NSComparisonResult) compareNames: (id) element;

- (void) print;

@end

#import <Foundation/Foundation.h>
#import "AddressCard.h"

@interface AddressBook: NSObject <NSCopying, NSCoding>

@property (nonatomic, copy) NSString *bookName;
@property (nonatomic, strong) NSMutableArray *book;

- (id) initWithName: (NSString *) name;
- (void) sort;
- (void) sort2;
- (void) addCard: (AddressCard *) theCard;
- (void) removeCard: (AddressCard *) theCard;
- (NSUInteger) entries;
- (void) list;
- (AddressCard *) lookup: (NSString *) theName;

@end

#import "AddressCard.h"

@implementation AddressCard

@synthesize name, email;

- (void) setName: (NSString *) theName andEmail: (NSString *) theEmail
{
    self.name = theName;
    self.email = theEmail;
}

// Compare the two names from the specified address cards
- (NSComparisonResult) compareNames: (id) element
{
    return [name compare: [element name]];
}

- (void) print
{
    NSLog (@"========================================");
    NSLog (@"|");
    NSLog (@"| %-31s |", [name UTF8String]);
    NSLog (@"| %-31s |", [email UTF8String]);
    NSLog (@"|");
    NSLog (@"|");
    NSLog (@"|");
    NSLog (@"|");
    NSLog (@"|     O             O     |");
    NSLog (@"========================================");
}

- (id) copyWithZone: (NSZone *) zone
{
    id newCard = [[[self class] allocWithZone: zone] init];
    [newCard assignName: name andEmail: email];
    return newCard;
}
- (void) assignName: (NSString *) theName andEmail: (NSString *) theEmail
{
    name = theName;
    email = theEmail;
}
- (void) encodeWithCoder: (NSCoder *) encoder
{
    [encoder encodeObject: name forKey: @"AddressCardName"];
    [encoder encodeObject: email forKey: @"AddressCardEmail"];
}
- (id) initWithCoder: (NSCoder *) decoder
{
    name = [decoder decodeObjectForKey: @"AddressCardName"];
    email = [decoder decodeObjectForKey: @"AddressCardEmail"];
    return self;
}
@end

#import "AddressBook.h"

@implementation AddressBook

@synthesize book, bookName;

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
    return [self initWithName: @"Unnamed Book"];
}

// Write our own book setter to create a mutable copy
-(void) setBook: (NSArray *) theBook
{
    book = [theBook mutableCopy];
}

- (void) sort
{
    [book sortUsingSelector: @selector(compareNames:)];
}

// Alternate sort using blocks

- (void) sort2
{
    [book sortUsingComparator:
        ^(id obj1, id obj2) {
            return [ [obj1 name] compare: [obj2 name] ];
        }];
}

- (void) addCard: (AddressCard *) theCard
{
    [book addObject: theCard];
}

- (void) removeCard: (AddressCard *) theCard
{
    [book removeObjectIdenticalTo: theCard];
}

- (NSUInteger) entries
{
    return [book count];
}

- (void) list
{
    NSLog (@"===== Contents of: %@ =====", bookName);

    for ( AddressCard *theCard in book )
        NSLog (@"%-20s %-32s", [theCard.name UTF8String],
               [theCard.email UTF8String]);

    NSLog (@"==========================================");
}

// lookup address card by name - assumes an exact match

-(AddressCard *) lookup: (NSString *) theName
{
    for ( AddressCard *nextCard in book )
        if ( [[nextCard name] caseInsensitiveCompare: theName]
             == NSOrderedSame )
            return nextCard;

    return nil;
}

-(void) encodeWithCoder: (NSCoder *) encoder
{
    [encoder encodeObject:bookName forKey: @"AddressBookBookName"];
    [encoder encodeObject:book forKey: @"AddressBookBook"];
}

- (id) initWithCoder: (NSCoder *) decoder
{
    bookName = [decoder decodeObjectForKey: @"AddressBookBookName"];
    book = [decoder decodeObjectForKey: @"AddressBookBook"];

    return self;
}

// Method for NSCopying protocol
- (id) copyWithZone: (NSZone *) zone
{
    id newBook = [[[self class] allocWithZone: zone] init];

    [newBook setBookName: bookName];

    // The following will do a shallow copy of the address book

    [newBook setBook: book];

    return newBook;
}
@end
```
