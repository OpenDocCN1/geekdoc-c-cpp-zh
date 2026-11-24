
```
[pool drain];
return 0;
}
```

## Program 15.14 Output

```
abstract class: A class defined so other classes can inherit from it adopt: To implement all the methods defined in a protocol archiving: Storing an object for later use
```

## The expression

```
(NSMutableDictionary dictionary)
```

creates an empty mutable dictionary You can add key-value pairs to the dictionary using the setObject:forKey: method. After the dictionary has been constructed, you can retrieve the value for a given key using the objectForKey: method. Program 15.14 shows how the three entries in the glossary were retrieved and displayed. In a more practical application, the user would type in the word to define and the program would search the glossary for its definition.

## Enumerating a Dictionary

Program 15.15 illustrates how a dictionary can be defined with initial key-value pairs using the dictionaryWithObjectsAndKeys: method. An immutable dictionary is created, and the program also shows how a fast enumeration loop can be used to retrieve each element from a dictionary one key at a time. Unlike array objects, dictionary objects are not ordered, so the first key-object pair placed in a dictionary might not be the first key extracted when the dictionary is enumerated.

## Program 15.15

```
#import <Foundation/NSObject.h>
#import <Foundation/NSString.h>
#import <Foundation/NSDictionary.h>
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSDictionary *glossary =
        [NSDictionary dictionaryWithObjectsAndKeys:
        @"A class defined so other classes can inherit from it",
        @"abstract class",
        @"To implement all the methods defined in a protocol",
        @"adopt",
        @"Storing an object for later use",
        @"archiving",
        nil];
    // Print all key-value pairs from the dictionary
    for ( NSString *key in glossary )
    NSLog ( @"%@ %@", key, [glossary objectForKey: key] );
    [pool drain];
    return 0;
}
```

## Program 15.15 Output

```
abstract class: A class defined so other classes can inherit from it adopt: To implement all the methods defined in a protocol archiving: Storing an object for later use
```

The argument to dictionaryWithObjectsAndKeys: is a list of object-key pairs (yes, in that order), each separated by a comma. The list must be terminated with the special nil object.

After the program creates the dictionary, it sets up a loop to enumerate its contents. As noted, the keys are retrieved from the dictionary in turn, in no special order. If you wanted to display the contents of a dictionary in alphabetical order, you could retrieve all the keys from the dictionary, sort them, and then retrieve all the values for those sorted keys in order. The method keysSortedByValueUsingSelector: does half of the work for you, returning the sorted keys in an array based on your sorting criteria.

We have just shown some basic operations with dictionaries here. Tables 15.6 and 15.7 summarize some of the more commonly used methods for working with immutable and mutable dictionaries, respectively. Because NSMutableDictionary is a subset of NSDictionary, it inherits its methods.

In Tables 15.6, 15.7, key, key1, key2, obj1, obj2, and obj3 are any objects, and size is an NSUInteger unsigned integer.

## Table 15.6 Common NSDictionary Methods

| Method | Description |
| :--- | :--- |
| `+ (id) dictionaryWithObjectsAndKeys: obj1, key1, obj2, key2, ..., nil` | Creates a dictionary with key-object pairs {key1, obj1}, {key2, obj2}, ... |
| `- (id) initWithObjectsAndKeys: obj1, key1, obj2, key2, ..., nil` | Initializes a newly allocated dictionary with key-object pairs {key1, obj1}, {key2, key2}, ... |
| `- (unsigned int) count` | Returns the number of entries in the dictionary |
| `-(NSEnumerator *) keyEnumerator` | Returns an NSEnumerator object for all the keys in the dictionary |
| `-(NSArray *) keysSortedByValueUsingSelector: (SEL) selector` | Returns an array of keys in the dictionary sorted according to the comparison method selector specifies |
| `-(NSEnumerator *) objectEnumerator` | Returns an NSEnumerator object for all the values in the dictionary |
| `-(id) objectForKey: key` | Returns the object for the specified key |

## Table 15.7 Common NSMutableDictionary Methods

| Method | Description |
| :--- | :--- |
| `+(id) dictionaryWithCapacity: size` | Creates a mutable dictionary with an initial specified size |
| `-(id) initWithCapacity: size` | Initializes a newly allocated dictionary to be of an initial specified size |
| `-(void) removeAllObjects` | Removes all entries from the dictionary |
| `-(void) removeObjectForKey: key` | Removes the entry for the specified key from the dictionary |
| `-(void) setObject: obj forKey: key` | Adds obj to the dictionary for the key key and replaces the value if key already exists |

## Set Objects

A set is a collection of unique objects, and it can be mutable or immutable. Operations include searching, adding, and removing members (mutable sets); comparing two sets; and finding the intersection and union of two sets.

To work with sets in your program, include the following line:

```
#import <Foundation/NSSet.h>
```

Program 15.16 shows some basic operations on sets. Say you wanted to display the contents of your sets several times during execution of the program. You therefore have decided to create a new method called printing. You add the print method to the NSSet class by creating a new category called Printing. NSMutableSet is a subclass of NSSet, so mutable sets can use the new print method as well.

## Program 15.16

## Chapter 15 Numbers, Strings, and Collections

```
#import <Foundation/NSObject.h>
#import <Foundation/NSObject.h>
#import <Foundation/NSValue.h>
#import <Foundation/NSArray.h>
#import <Foundation/NSString.h>

// Create an integer object
#define INTOBJ(v) [NSNumber numberWithInteger: v]

// Add a print method to NSSet with the Printing category
@interface NSSet (Printing);
- (void) print;
@end

@implementation NSSet (Printing);
- (void) print {
    printf ("");
    for (NSNumber * element in self)
        printf (" %li ", (long) [element integerValue]);
    printf ("\n");
}
@end

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSMutableSet *set1 = [NSMutableSet setWithObjects:
        INTOBJ(1), INTOBJ(3), INTOBJ(5),
        INTOBJ(10), INTOBJ(10), nil];
    NSSet *set2 = [NSSet setWithObjects:
        INTOBJ(5), INTOBJ(100), INTOBJ(3), INTOBJ(5), nil];
    NSSet *set3 = [NSSet setWithObjects:
        INTOBJ(12), INTOBJ(200), INTOBJ(3), nil];
    NSLog(@"set1: ");
    [set1 print];
    NSLog(@"set2: ");
    [set2 print];

    // Equality test
    if ([set1 isEqualToSet: set2] == NO)
        NSLog(@"set1 equals set2;");
    else
        NSLog(@"set1 is not equal to set2");

    // Membership test
    if ([set1 containsObject: INTOBJ(10)] == YES)
        NSLog(@"set1 contains object 10;");
    else
        NSLog(@"set1 does not contain 10");

    if ([set2 containsObject: INTOBJ(10)] == YES)
        NSLog(@"set2 contains object 10;");
    else
        NSLog(@"set2 does not contain 10");

    // add and remove objects from mutable set set1
    [set1 addObject: INTOBJ(4)];
    [set1 removeObject: INTOBJ(10)];
    NSLog(@"set1 after adding 4 and removing 10: ");
    [set1 print];

    // get intersection of two sets
    [set1 intersectSet: set2];
    NSLog(@"set1 intersect set2: ");
    [set1 print];

    // union of two sets
    [set1 unionSet: set1];
    NSLog(@"set1 union set3: ");
    [set1 print];

    [pool drain];
    return 0;
}
```

## Program 15.16 Output

```
set1:
{ 10 1 5 }
set2:
{ 100 -3 5 }
set1 is not equal to set2
set2 does not contain 10
set1 after adding 4 and removing 10:
{ 1 5 4 }
set1 intersect set2:
{ 3 5 }
set1 union set3:
{ 12 3 5 200 }
```

The print method uses the fast enumeration technique previously described to retrieve each element from the set. You also defined a macro called FOREACH to create an object from an integer value. This enables you to make your program more concise and saves some unnecessary typing. Of course, your print method is not that general because it works only with sets that have integer members in them. But it's a good reminder here of how to add methods to a class through a category. (Note that the C library's printf routine is used in the print method to display the elements of each set on a single line.)
setWithObjects: creates a new set from a nil-terminated list of objects. After creating three sets, the program displays the first two using your new print method. The isEqualToSet: method then tests whether set1 is equal to set2—it isn't.

The containsObject: method sees first whether the integer 10 is in set1 and then whether it is in set2. The Boolean values the method returns verify that it is in the first set, not in the second.

The program next uses the addObject: and removeObject: methods to add and remove 4 and 10 from set1, respectively. Displaying the contents of the set verifies that the operations were successful.

You can use the intersect: and union: methods to calculate the intersection and union of two sets. In both cases, the result of the operation replaces the receiver of the message.

The Foundation framework also provides a class called NSCountedSet. These sets can represent more than one occurrence of the same object; however, instead of the object appearing multiple times in the set, a count of the number of times is maintained. So the first time an object is added to the set, its count is 1. Subsequently adding the object to

> "A more general method could invoke each object's description method for displaying each member of the set. That would allow sets containing any types of objects to be displayed in a readable format. Also note that you can display the contents of any collection with a single call to NSLog, using the "print object" format characters "%@"."
