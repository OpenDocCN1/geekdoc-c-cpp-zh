```
// Basic String Operations - Continued

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSString *str1 = @"This is string A";
        NSString *res;
        NSRange  subRange;

        // Extract first 3 chars from string

        res = [str1 substringToIndex: 3];
        NSLog (@"First 3 chars of str1: %@", res);

        // Extract chars to end of string starting at index 5

        res = [str1 substringFromIndex: 5];
        NSLog (@"Chars from index 5 of str1: %@", res);

        // Extract chars from index 8 through 13 (6 chars)

        res = [[str1 substringFromIndex: 8] substringToIndex: 6];
        NSLog (@"Chars from index 8 through 13: %@", res);

        // An easier way to do the same thing

```