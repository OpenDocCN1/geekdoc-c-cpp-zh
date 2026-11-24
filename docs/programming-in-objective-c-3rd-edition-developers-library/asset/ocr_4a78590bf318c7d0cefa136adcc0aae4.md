```
subRange = [str1 rangeOfString: @"string A"];
NSLog (@"String is at index %lu, length is %lu",
subRange.location, subRange.length);

subRange = [str1 rangeOfString: @"string B"];
if (subRange.location == NSNotFound)
NSLog (@"String not found");
else
NSLog (@"String is at index %lu, length is %lu",
subRange.location, subRange.length);
[pool drain];
return 0;
}
```

# Program 15.4 Output

```
First 3 chars of str1: Thi
Chars from index 5 of str1: is string A
Char from index 8 through 13: string
String is at index 8, length is 8
String not found
```

The `substringToIndex:` method creates a substring from the leading characters in a string up to but not including the specified index number. Because indexing begins at 0, the argument of 3 extracts characters 0, 1, and 2 from the string and returns the resulting string object. For any of the string methods that take an index number as one of their arguments, you get a “Range or index out of bounds” error message if you provide an invalid index number in the string.

The `substringFromIndex:` method returns a substring from the receiver beginning with the character at the specified index and up through to the end of the string.
The expression

```
res = [str1 substringFromIndex: 8] substringToIndex: 6];
```

shows how the two methods can be combined to extract a substring of characters from inside a string. The `substringFromIndex:` method is first used to extract characters from index number 8 through the end of the string; then `substringToIndex:` is applied to the result to get the first six characters. The net result is a substring representing the range of characters (8, 6) from the original string.

The `substringWithRange:` method does in one step what we just did in two: It takes a range and returns a character in the specified range. The special function

```
NSMakeRange (8, 6)
```

creates a range from its argument and returns the result. This is given as the argument to the `substringWithRange:` method.