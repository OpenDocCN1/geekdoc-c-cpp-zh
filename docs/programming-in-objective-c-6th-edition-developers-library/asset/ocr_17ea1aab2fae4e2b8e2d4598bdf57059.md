```
if ([str1 isEqualToString: res] == YES)
    NSLog (@"str1 == res");
else
    NSLog (@"str1 != res");

// Test if one string is <, == or > than another

compareResult = [str1 compare: str2];

if (compareResult == NSOrderedAscending)
    NSLog (@"str1 < str2");
else if (compareResult == NSOrderedSame)
    NSLog (@"str1 = str2");
else // must be NSOrderedDescending
    NSLog (@"str1 > str2");

// Convert a string to uppercase

res = [str1 uppercaseString];
NSLog (@"Uppercase conversion: %@", [res UTF8String]);

// Convert a string to lowercase

res = [str1 lowercaseString];
NSLog (@"Lowercase conversion: %@", res);

NSLog (@"Original string: %@", str1);
}
return 0;
}
```