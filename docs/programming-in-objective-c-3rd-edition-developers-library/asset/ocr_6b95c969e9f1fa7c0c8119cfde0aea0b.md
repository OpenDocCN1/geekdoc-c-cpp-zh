```
// Search and replace all occurrences

search = @"a*";
replace = @"X*";

subtr = [mstr rangeOfString: search];

while (subtr.location != NSNotFound) {
    [mstr replaceCharactersInRange: subtr
        withString: replace];
    subtr = [mstr rangeOfString: search];
}

NSLog (@"%@", mstr);

[pool drain];
return 0;
}
```

# Program 15.5 Output

This is string A
This is mutable string A
This is mutable string A and string B
This is mutable string A and string B and string C
This is mutable string B and string C
This is mutable string C
This is string A
This is a mutable string
An example of a mutable string
An example of X mutXble string

# The declaration

```
NSMutableString *mstr;
```

declares mstr to be a variable of the program. The line

```
mstr = [NSMutableString stringWithString: str1];
```

sets mstr to the string object whose contents are a copy of the characters in str1, or
"This is string A". When the stringWithString: method is sent to the
NSMutableString class, a mutable string object is returned. When its sent to the
NSString class, as in Program 15.5, you get an immutable string object instead.
The insertString:atIndex: method inserts the specified character string into the
receiver beginning at the specified index number. In this case, you insert the string
"*" mutable into the string beginning at index number 7, or in front of the eighth char-
acter in the string. Unlike the immutable string object methods, no value is returned here
because the receiver is modified—you can do that because it's a mutable string object.