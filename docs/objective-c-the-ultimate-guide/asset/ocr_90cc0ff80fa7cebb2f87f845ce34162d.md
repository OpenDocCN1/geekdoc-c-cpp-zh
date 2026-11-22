4 – (float)floatValue;
As a float, it returns the floating-point value of the receiver’s text.
5 – (BOOL)hasPrefix:(NSString *)aString;
A Boolean value indicates if a provided string matches the receiver’s beginning characters.
6 – (BOOL)hasSuffix:(NSString *)aString;
A Boolean value indicates if a provided string matches the receiver’s terminating characters.
7 – (id)initWithFormat:(NSString *)format ...;
Returns an NSString object created by formatting a given format
string as a template and then substituting the remaining argument
values.
8 – (NSInteger)integerValue;
The NSInteger value of the receiver’s text is returned.
9 – (BOOL)isEqualToString:(NSString *)aString;
Returns a Boolean value indicating if a provided string and the
receiver are equal using a literal Unicode-based comparison.
10 – (NSUInteger)length;
The number of Unicode characters in the receiver is returned.
11 – (NSString *)lowercaseString;
The lowercase representation of the receiver is returned.
12 – (NSRange)rangeOfString:(NSString *)aString;
The range of the first occurrence of a specified string within the
receiver is returned.
13 – (NSString *)stringByAppendingFormat:(NSString *)format ...;
Returns a string created by attaching a string formed from a
provided format string and the following parameters to the
receiver.
14 – (NSString *)stringByTrimmingCharactersInSet:(NSCharacterSet
*)set;
Returns a new string created by eliminating characters from both
ends of the receiver part of a specific character set.
15 – (NSString *)substringFromIndex:(NSUInteger)anIndex;
Returns a new string containing the receiver’s characters from the
one at the provided index to the end.

The following example employs a few of the functions discussed above:

```
#import <Foundation/Foundation.h>

int main ()
{
    NSString *str1 = @"Hello";
    NSString *str2 = @"Everyone";
    NSString *str3;
    int len ;
}
```