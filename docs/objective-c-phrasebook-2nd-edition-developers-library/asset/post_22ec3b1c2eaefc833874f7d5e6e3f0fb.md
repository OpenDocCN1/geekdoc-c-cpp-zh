
you trivially dump the contents of the collection in a file using the default property list format.

These methods are not magic. They will only work if the collections do not contain any types that cannot be stored in a property list.

If you pass **YES** as the second parameter, the method will ensure that the representation on disk is always consistent. It will write the property list to a temporary file and will then rename this file when the writing is finished.

Running the code from the start of this section will generate an **example.plist** file that contains an array as the root element and four strings inside it.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<array>
    <string>containing</string>
    <string>string</string>
    <string>objects</string>
</array>
</plist>
```

From: example.plist

With current versions of OS X, this approach will use the XML property list format. As you can see, this is quite verbose. The older OpenStep property list format used brackets for arrays and double quotes for strings, so it would have been a bit less than half the size. Converting this to the binary format reduces the file size from 294 bytes to 82.

For a property list this small, the space reduction is irrelevant. Both formats are likely to fit into a single allocation unit on disk, so they will take the same amount of on-disk space. The parsing time will be trivial for both.

This is not true with larger property lists, however. Safari, for example, stores your history in a binary property list. At the moment, mine is 15MB. If I convert it to the XML format, it becomes 34MB. The parsing overhead also increases, both in terms of CPU time and memory usage.

Unfortunately, the collection classes won't write out property list versions of themselves in anything other than the default (XML) format. Instead, you must use the `NSPropertyListSerialization` class, which we'll look at over the next few sections.

The property list formats are all hierarchical. They do not support writing cyclical data structures. The second array in this example contains a pointer to itself. The behavior when writing this to a property list is undefined. On OS X, only the elements before the recursive pointer are stored in the file. Any objects appearing after it are ignored.

## Reading Data from Property Lists

```objc
NSArray *array =
[NSArray arrayWithContentsOfFile:
@"Example.plist"];
NSData *data = [NSData dataWithContentsOfFile:
@"Example.plist"];
NSMutableArray *mutable =
[NSPropertyListSerialization
propertyListFromData:data
mutabilityOption:
NSPropertyListMutableContainersAndLeaves
format:NULL
errorDescription:NULL];
NSCAssert([mutable isKindOfClass:
[NSArray class],
@"Should have read an array"]);
[mutable appendObject: @"suffix"];
```

From: readlist.m

There are two ways of reading in a property list. The first is to use the inverse of the method that we just looked at for writing them. Both of the collection classes that support property list serialization have an -initWithContentsOfFile: initializer, as well as a corresponding constructor.

This sounds easy, but there are some complications. The most important one is that property lists do not store any information about mutability. An NSString and an NSMutableString, for example, are stored in exactly the same way.

When you read back a property list, which should you get? If you read back an array by sending +arrayWithContentsOfFile: message to the NSArray class, you get an immutable array. If you send the same message to an NSMutableArray, you will get a mutable array.

That's fine for the outer element in the property list, but what about the objects inside the array? In both of these cases, you will get arrays filled with immutable objects. This may not be what you want.

If you want to read back mutable objects, you need to use NSPropertyListSerialization. This class handles reading and writing property lists and provides much finer-grained control than the various collection classes.

> Note: If you read the latest version of Apple's documentation, you will see that the method we use on NSPropertyListSerialization is marked for future deprecation. This is because it was introduced in the period when Apple started using error: parameters, but before they introduced the NSError class. Unfortunately, the method that is recommended to replace it does not yet provide equivalent functionality.

When you read a property list using this class, you can pass a mutability option as a parameter. There are three possible options for this. The default is for all of the objects to be immutable. The option used in the example at the start of this chapter goes to the other extreme, making everything mutable. Appending a suffix to one of the strings in the array demonstrates this.

The third option is somewhere in the middle. It makes container objects mutable, but other objects (strings, numbers, dates, and so on) immutable. This is useful when you want to modify the structure of the property list but not any of the leaf elements.

When you read a property list in this way, the property list serialization class will tell you what the format of the property list was.

## Converting Property List Formats

```objc
NSString *file =
    [NSString stringWithUTF8String: argv[1]];
NSData *data = [NSData dataWithContentsOfFile:
                    file];

id plist = [NSPropertyListSerialization
            propertyListWithData: data
            options: 0
            format: &fmt
            error: NULL];

if (fmt == NSPropertyListBinaryFormat_v1_0)
{
    return 0;
}
else {
    data = [NSPropertyListSerialization
            dataWithPropertyList: plist
            format: NSPropertyListBinaryFormat_v1_0
            options: 0
            error: NULL];
    [data writeToFile: file atomically: NO];
}
```

From: makebinaryplist.m

On OS X, you cannot write property lists in the OpenStep format, but you can still use the two other forms. In general, you should use the binary format for storing private data and the XML format for anything that the user might want to edit with other tools.

These are not hard-and-fast rules. The point of the property list format is that you can losslessly convert between the representations, so you might use the binary format everywhere—because it is denser and faster to parse—and expect the user to convert the property list if he wants to modify them.

You can choose which format you use when you write a file using NSPropertyListSerialization. This class also, helpfully, tells you what the format of the property list is currently when you read it in.

Note: The methods used in the example at the start of this section were introduced with OS X 10.6. If you are using an older version of OS X, you can replace the read method that we looked at in the last section and the corresponding write method.

It's quite common to want to store property lists in binary format for efficiency. Your users will then decide that they want to poke these files in a text editor, so they'll use the plutil tool to convert them to XML format. They will then, of course, forget to convert them back, so your program will read them back slowly the next time.

If you are not going to modify a property list every time your program runs, it's worth checking whether the format is still binary when you load it and then rewriting it in this format if it isn't.

## Storing User Defaults

```objc
NSUserDefaults *def =
    [NSUserDefaults standardUserDefaults];
id persistentString =
    [def stringForKey: @"example"];
NSLog(@"Old value: %@", persistentString);
if (argc > 1) {
    id new = [NSString stringWithUTF8String: argv[1]];
    [def setObject: new
        forKey: @"example"];
    [def synchronize];
}
```

From: defaults.m

The user defaults system is one of the biggest users of property lists. If you look in the ~/Library/Preferences directory, you will see a lot of property list files. These files store preferences for the current user. There is a corresponding global directory in /Library/Preferences.

Every application has its own defaults domain, typically a reverse-DNS notation string (for example com.apple.TextEdit). The NSUserDefaults class can access data from this domain.

The user defaults system will read data from a variety of sources. One of the most useful is the command line. You can specify key-value pairs as command-line arguments to any OS X application, which is incredibly useful when
