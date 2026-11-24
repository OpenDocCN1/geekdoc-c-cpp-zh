# 334 Chapter 15 Numbers, Strings, and Collections

# Program 15.5

```
// Basic String Operations - Mutable Strings

#import <Foundation/NSObject.h>
#import <Foundation/NSString.h>
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSString *str1 = @"This is string A";
    NSString *search, *replace;
    NSMutableString *mstr;
    NSRange substr;

    // Create immutable string from nonmutable
    mstr = [NSMutableString stringWithString: str1];
    NSLog (@"%@", mstr);

    // Insert characters
    [mstr insertString: @" mutable" atIndex: 7];
    NSLog (@"%@", mstr);

    // Effective concatenation if insert at end
    [mstr insertString: @" and string B" atIndex: [mstr length]];
    NSLog (@"%@", mstr);

    // Or can use appendString directly
    [mstr appendString: @" and string C"];
    NSLog (@"%@", mstr);

    // Delete substring based on range
    [mstr deleteCharactersInRange: NSMakeRange (16, 13)];
    NSLog (@"%@", mstr);

    // Find range first and then use it for deletion
    substr = [mstr rangeOfString: @"string B and "];
```