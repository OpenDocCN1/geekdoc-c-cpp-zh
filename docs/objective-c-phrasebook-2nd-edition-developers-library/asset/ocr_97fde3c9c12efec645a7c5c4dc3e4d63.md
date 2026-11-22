# Processing a String One Character at a Time

```
```
for (NSUInteger i=0; i<[aString length]; i++) {
    unichar c =
    [aString characterAtIndex: i];
    // Process character c
}
```
```

From: stringIterateSlow.m

The NSString class is a class cluster. It is an abstract class, and when you create one you get an instance of some private subclass. Two primitive methods must be implemented by any NSString subclass: -length and -characterAtIndex:. The first of these returns the length, and the second returns the character at a specific index in the string.

If you need to do something with every character in the string, you can iterate over it in a simple loop, calling this method repeatedly. This is quite inefficient, because it requires a message send for each character. This is significantly more expensive than accessing characters in a C string. This version also sends a -length message for every character, which is only required if the length might change during iteration.

One alternative is to get a C string and work on that. You could, for example, send a -UTF8String message to the string and then