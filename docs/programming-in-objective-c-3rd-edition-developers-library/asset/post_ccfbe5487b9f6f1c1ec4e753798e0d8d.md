
Of course, if you just wanted to delete an occurrence of a string, you could use the deleteCharactersInRange: method instead, as you've already seen.

Finally, the NSMutableString class also contains a method called replaceOccurrencesOfString:withString:options:range:, that you can use to do a search-and-replace-all on a string. In fact, you could have replaced the while loop from Program 15.5 with this single statement:

```
[mstr replaceOccurrencesOfString: search
withString: replace
options: nil
range: NSMakeRange (0, [mstr length]));
```

This achieves the same result and averts the potential of an infinite loop because the method prevents such a thing from happening.

## Where Are Those Objects Going?

Programs 15.4 and 15.5 deal with many string objects that various NSString and NSMutableString methods create and return. As discussed at the beginning of this chapter, you are not responsible for releasing the memory these objects use; the objects' creators are. Presumably, the creators have added all these objects to the autorelease pool, and the objects will be freed when the pool is drained. However, be aware that if you are developing a program that creates a lot of temporary objects, the memory these objects use can accumulate. In such cases, you might need to adopt different strategies that allow for memory to be released during your program's execution, not just when the autorelease pool is drained. Chapter 17 describes this concept. For now, just realize that these objects take up memory that can expand as your program executes.

The NSString class contains more than 100 methods that can work with string objects. Table 15.2 summarizes some of the more commonly used ones, and Table 15.3 lists some of the additional methods that the NSMutableString class provides. Some other NSString methods (such as working with pathnames and reading the contents of a file into a string) are introduced to you throughout the remainder of this book. You should look at the documentation for the NSString class to just get a better idea of the wide variety of methods that are at your disposal.

### Table 15.2 Common NSString Methods

| Method | Description |
| :--- | :--- |
| +(id) stringWithContentsOfFile: path encoding: enc error: err | Creates a new string and sets it to the path contents of a file specified by path using character encoding enc, returning error in err if non-nil |
| +(id) stringWithContentsOfURL: url encoding: enc error: err | Creates a new string and sets it to the contents of url using character encoding enc, returning error in err if non-nil |
| +(id) string | Creates a new empty string |
| +(id) stringWithString: nstring | Creates a new string, setting it to nstring |
| + (NSString *) stringWithFormat: format, arg1, arg2, arg3 ... | Creates a new string according to the specified format and arguments arg1, arg2, arg3 ... |
| -(id) initWithString: nstring | Sets a newly allocated string to nstring |
| -(id) initWithContentsOfFile: path encoding: enc error: err | Sets a string to the contents of a file specified by path |
| -(id) initWithContentsOfURL: url encoding: enc error: err | Sets a string to the contents of url (NSURL *) using character encoding enc, returning error in err if non-nil |
| -(NSUInteger) length | Returns the number of characters in the string |
| -(unichar) characterAtIndex: i | Returns the Unicode character at index i |
| -(NSString *) substringFromIndex: i | Returns a substring from the character at i to the end |
| -(NSString *) substringWithRange: range | Returns a substring based on a specified range |
| -(NSString *) substringToIndex: i | Returns a substring from the start of the string up to the character at index i |
| -(NSComparator *) caseInsensitiveCompare: nstring | Compares two strings, ignoring case |
| -(NSComparator *) compare: nstring | Compares two strings |
| -(BOOL) hasPrefix: nstring | Tests whether a string begins with nstring |
| -(BOOL) hasSuffix: nstring | Tests whether a string ends with nstring |
| -(BOOL) isEqualToString: nstring | Tests whether two strings are equal |
| -(NSString *) capitalizedString | Returns a string with the first letter of every word capitalized (and the remaining letters in each word converted to lower case) |
| -(NSString *) lowercaseString | Returns a string converted to lower case |
| -(NSString *) uppercaseString | Returns a string converted to upper case |
| -(const char *) UTF8String | Returns a string converted to a UTF-8 C-style character string |
| -(double) doubleValue | Returns a double precision floating point representation of the string |
| -(float) floatValue | Returns a floating point representation of the string |
| -(NSInteger) integerValue | Returns an NSInteger representation of the string |
| -(int) intValue | Returns the integer representation of the string |

In Tables 15.2 and 15.3, url is an NSURL object, path is an NSString object specifying the path to a file, nstring is an NSString object, i is an NSInteger value representing a valid character number in a string, enc is an NSStringEncoding object that specifies the character encoding, error is an NSError object that describes an error if one occurs, size and opts are NSUIntegers, and range is an NSRange object indicating a valid range of characters within a string.

The methods in Table 15.3 either create or modify NSMutableString objects.

| Method | Description |
| :--- | :--- |
| + (id) stringWithCapacity: size | Creates a string initially containing size characters. |
| - (id) initWithCapacity: size | Initializes a string with an initial capacity of size characters. |
| - (void) setString: nstring | Sets a string to nstring. |
| - (void) appendString: nstring | Appends nstring to the end of the receiver. |
| - (void) deleteCharactersInRange: range | Deletes characters in a specified range. |
| - (void) insertString: nstring atIndex: i | Inserts nstring into the receiver starting at index i. |
| - (void) replaceCharactersInRange: range withString: nstring | Replaces characters in a specified range with nstring. |
| - (void) replaceOccurrencesOfString: nstring withString: nstring2 options: opts range: range | Replaces all occurrences of nstring with nstring2 within a specified range and according to options opts. Options can include a bitwise-ORed combination of NSBackwardsSearch (the search starts from the end of the range), NSAnchoredSearch (nstring must match from the beginning of the range only), NSLiteralSearch (performs a character-by-character comparison), and NSCaseInsensitiveSearch. |

NSString objects are used extensively throughout the remainder of this text. If you need to parse strings into tokens, you can take a look at Foundation’s NSScanner class.

## Array Objects

A Foundation array is an ordered collection of objects. Most often, elements in an array are of one particular type, but that’s not required. Just as there are mutable and immutable strings, there are mutable and immutable arrays. Immutable arrays are handled by the NSArray class, whereas mutable ones are handled by NSMutableArray. The latter is a subclass of the former, which means it inherits its methods.

Program 15.6 sets up an array to store the names of the months of the year and then prints them.

### Program 15.6

```
#import <Foundation/Foundation.h>
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char *argv[])
{
    int i;
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    // Create an array to contain the month names

    NSArray *monthNames = [NSArray arrayWithObjects:
    @"January", @"February", @"March", @"April",
    @"May", @"June", @"July", @"August", @"September",
    @"October", @"November", @"December", nil ];

    // Now list all the elements in the array

    NSLog (@"Month Name");
    NSLog (@"===== ====");

    for (i = 0; i < 12; ++i)
        NSLog (@"%2i %@", i + 1, [monthNames objectAtIndex: i]);

    [pool drain];
    return 0;
}
```

### Program 15.6 Output

| Month | Name |
|-------|------|
| 1 | January |
| 2 | February |
| 3 | March |
| 4 | April |
| 5 | May |
| 6 | June |
| 7 | July |
| 8 | August |
| 9 | September |
| 10 | October |
| 11 | November |
| 12 | December |
