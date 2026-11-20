Notice that the file path argument is itself an NSString.

> **Note**
> Character encodings are a complicated subject and oftopic for this book. The examples use plain ASCII characters. ASCII characters are legal one-byte UTF8 (Unicode) characters.

NSString is a large class (over 100 methods) with methods for creating strings from files, from URLs, and from other strings. It has methods for comparing strings, getting substrings, writing strings to a file or URL, formatting strings, and a number of special-purpose methods for working with strings that are file system paths. NSString objects are used throughout Objective-C. In addition to the obvious use for manipulating text and file system paths, NSString objects are heavily used as keys with the Foundation dictionary classes.

# NSString Examples

This section shows a few examples of some of the things you can do with NSString objects. Each code snippet is followed by the results of executing the code it contains.

# NSLog

```
NSLog( @"The sky is %@.", @"blue" );
```

The preceding line of code results in this output:

The sky is blue.

# Notice:

+   - NSLog's format string is itself an NSString.
+   - NSLog sends the argument corresponding to the %@ specifier a description message. The text of the NSString returned by the description method replaces the %@ in the output. NSString's implementation of description just returns self.

# Finding the Length of an NSString

```
NSString *string = @"A string to measure";
NSUInteger stringLength = [string length];
NSLog( @"The length is: %d.", stringLength);
```

results in:

The length is: 19.

# Obtaining an Uppercase NSString

```
NSString *string1 = @"Make me taller.";
NSString *string2 = [string1 uppercaseString];
NSLog( @"Uppercased string: %@, string2 );
```