```
NSData *data = ...
const char* constantBytes = [data bytes];
```

If you need to do something with your bytes besides read them, or if you want to create the content of a byte buffer from scratch, you must use NSData's mutable subclass NSMutableData. Both the number and contents of NSMutableData's bytes are changeable.

You can get a pointer to an NSMutableData object's byte buffer with the method mutableBytes:

```
NSMutableData *mutableData = [NSMutableData dataWithLength: 100];
char* mutableBytes = [myMutableData mutableBytes];
```

The first line of the preceding example creates an NSMutableData object with a 100-byte long buffer. The second line obtains a pointer to the first byte in the buffer. Of course, mutableBytes is a bare C pointer. It would be a very bad idea to use it to write to an address beyond the address of the following byte:

```
mutableBytes[[myMutableData length] - 1]
```

# File to NSData and Back

NSData has methods for moving your bytes in and out of files:

```
NSString* pathToFile = ...
```

```
NSData *myData = [NSData dataWithContentsOfFile: pathToFile];
```

```
NSString* pathToOutputFile = ...
```

```
[myData writeToFile: pathToOutputFile atomically: YES];
```

If the atomically: argument is YES, the bytes are written to a backup file. When the write is complete, the backup file is renamed to the name specified by the path argument.

# NSURL

Apple is moving toward using URLs to specify file resources as well as network resources. They are replacing methods that refer to a file by path with methods that refer to the file with a file:// URL. Instead of using an NSString to hold a URL, Foundation wraps the URL string in an NSURL object. NSURL is used for both file URLs and network URLs:

```
NSURL *someFile = [NSURL fileURLWithPath: @"//Users/clrair/notes.txt"];
NSURL *website =
[NSURL URLWithString: @"http://www.chromaticbytes.com"];
NSLog(@"Host: %@ URL: %@", [someFile host], [someFile absoluteString]);
NSLog(@"Host: %@ URL: %@", [website host], [website absoluteString]);
```