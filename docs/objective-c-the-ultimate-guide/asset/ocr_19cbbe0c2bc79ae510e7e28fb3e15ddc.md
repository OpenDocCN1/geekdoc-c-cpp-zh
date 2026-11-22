offset. For example, the code below reads 5 bytes from offset 10 in a file. The data read is returned in the form of an NSData object:

```
NSFileHandle *file;
NSData *databuffer;
.file = [NSFileHandle fileHandleForReadingAtPath:
 @"/tmp/myfiles.txt"];
if (file == nil)
    NSLog(@"Failed to open the file");
[file seekToFileOffset: 10];
databuffer = [file readDataOfLength: 5];
[file closeFile];
```

# DATA SAVING TO A FILE

The writeData method writes the data in an NSData object to the file beginning at the offset point. In Objective-C, it should be noted that this does not insert data but rather replaces any existing data in the file at the relevant spot.

To see this in action, we must first create a file. Create a file called quickfox.txt in the /tmp directory, enter the following content, and save it:

The quick brown fox overtook the sluggish hound.

Next, we'll develop a program that opens the file for updating, navigates to position 10, and then adds some data there:

```
#import <Foundation/Foundation.h>
int main (int argc, const char * argv[])
{
    @autoreleasepool {
    NSFileHandle *file;
    NSMutableData *data;
    const char *bytestring = "black dog";
    data = [NSMutableData dataWithBytes:bytestring
    length:strlen(bytestring)];
```