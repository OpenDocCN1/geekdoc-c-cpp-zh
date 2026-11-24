
## Note

This might be the most instructive exercise in the entire text, but it's not easy! Figure 15.6 shows what a sample MusicCollection called myMusic might look like. It has three playlists, which include the main playlist library. The library contains five songs. playlist1 has two songs, and playlist2 has one. Here are some hints: Make good use of the NSMutableArray class and just store references (and not copies) of your songs in each new playlist. (Use the addObject: method to do that.)

![](img/5c938370611bc26a999128688b854a97_362_0.png)

### Figure 15.6 Example music collection data structures

- 10. Write a program that takes an NSArray of NSNumber objects (where each NSNumber represents an integer) and produces a frequency chart that lists each integer and how many times it occurs in the array. Use an NSCountedSet object to construct your frequency counts.

- 11. When the addCard: method is used to add an address card to the address book, who owns that address card? Can any of the information on that card later be changed that would affect the card stored in the address book? Can you think of a safer way to implement the addCard: method?

## 16. Working with Files

The Foundation framework enables you to get access to the file system to perform basic operations on files and directories. This is provided by `NSFileManager`, whose methods include the capability to

- Create a new file
- Read from an existing file
- Write data to a file
- Rename a file
- Remove (delete) a file
- Test for the existence of a file
- Determine the size of a file as well as other attributes
- Make a copy of a file
- Test two files to see whether their contents are equal

Many of these operations can also be performed on directories. For example, you can create a directory, read its contents, or delete it. Another feature is the ability to `link` files. That is, the ability to have the same file exist under two different names, perhaps even in different directories.

To open a file and perform multiple read-and-write operations on the file, you use the methods provided by `NSFileHandle`. The methods in this class enable you to

- Open a file for reading, writing, or updating (reading and writing)
- Seek to a specified position within a file
- Read or write a specified number of bytes from and to a file

The methods provided by `NSFileHandle` can also be applied to devices or sockets. However, we focus only on dealing with ordinary files in this chapter.

The `NSURL` class allows you to work with URLs in your applications. We take a look at this class with a simple example that shows how you can read data from the Internet.

The `NSBundle` class provides methods that allow you to work with your *application's bundle*. This includes the ability to search the bundle for specific resources (for example, all JPEG images). We touch on this class lightly toward the end of the chapter.

### Managing Files and Directories: `NSFileManager`

A file or directory is uniquely identified to `NSFileManager` using a *pathname* to the file. A pathname is an `NSString` object that can either be a relative or full pathname. A *relative pathname* is one that is relative to the current directory. So, the filename `copy1.m` would mean the file `copy1.m` in the current directory. Slash characters separate a list of directories in a path. The filename `ch16/copy1.m` is also a relative pathname, identifying the file `copy1.m` stored in the directory `ch16`, which is contained in the current directory.

Full pathnames, also known as *absolute pathnames*, begin with a leading `/`. Slash is actually a directory, called the *root directory*. On my Mac, the full pathname to my home directory is `/Users/stevekochan`. This pathname specifies three directories: `/` (the root directory), Users, and stevekochan.

The special tilde character (~) is used as an abbreviation for a user’s home directory. ~linda would, therefore, be an abbreviation for the user linda’s home directory, which might be the path /Users/linda/linda. A solitary tilde character indicates the current user’s home directory, meaning the pathname ~/copy1.m would reference the file copy1.m stored in the current user’s home directory. Other special UNIX-style pathname characters, such as . for the current directory and .. for the parent directory, should be removed from pathnames before they’re used by any of the Foundation file-handling methods. An assortment of path utilities are available that you can use for this, and they’re discussed later in this chapter.

Try to avoid hard-coding pathnames into your programs. As you’ll see in this chapter, methods and functions are available that enable you to obtain the pathname for the current directory, a user’s home directory, and a directory that can be used for creating temporary files. You should avail yourself of these as much as possible. You’ll see later in this chapter that Foundation has a function for obtaining a list of special directories, such as a user’s Documents directory. This function is useful for developing both OS X and iOS applications.

Table 16.1 summarizes some basic NSFileManager methods for working with files. In that table, path, path1, path2, from, and to are all NSString objects; attr is an NSDictionary object; and err is a pointer to an NSError object that you can provide to get more information about a particular error. If you specify NULL for err, the default action will be taken, which for methods that return a BOOL is to return YES if the operation succeeds and NO if it fails. We do not cover the use of this object in this chapter.

| Method | Description |
| :--- | :--- |
| - (NSData *) contentsAtPath: path | Reads data from a file |
| - (BOOL) createFileAtPath: path contents: (NSData *) data attributes: attr | Writes data to a file |
| - (BOOL) removeItemAtPath: path error: err | Removes a file |
| - (BOOL) moveItemAtPath: fromPath: toPath: to error: err | Renames or moves a file (to cannot already exist) |
| - (BOOL) copyItemAtPath: fromPath: toPath: to error: err | Copies a file (to cannot already exist) |
| - (BOOL) contentsEqualAtPath: path1 andPath: path2 | Compares contents of two files |
| - (BOOL) fileExistsAtPath: path | Tests for file existence |
| - (BOOL) isReadableFileAtPath: path | Tests whether file exists and can be read |
| - (BOOL) isWritableFileAtPath: path | Tests whether file exists and can be written |
| - (NSDictionary *) attributesOfItemAtPath: path error: err | Gets attributes for file |
| - (BOOL) setAttributesOfItemAtPath: attr error: err | Changes file attributes |

### Table 16.1 Common NSFileManager File Methods

Each of the file methods is invoked on an NSFileManager object that is created by sending a defaultManager message to the class, like so:

Click here to view code image

```
NSFileManager *fm;
...
fm = [NSFileManager defaultManager];
```

For example, to delete a file called todolist from the current directory, you first create the NSFileManager object as shown previously and then invoke the removeItemAtPath: method, like so:

Click here to view code image

```
[fm removeItemAtPath: @"todolist" error: NULL];
```

You can test the result that is returned to ensure that the file removal succeeds:

Click here to view code image

```
if ([fm removeItemAtPath: @"todolist" error: NULL] == NO) {
    NSLog (@"Couldn't remove file todolist");
    return 1;
}
```

The attributes dictionary enables you to specify, among other things, the permissions for a file you are creating or to obtain or change information for an existing file. For file creation, if you specify nil for this parameter, the default permissions are set for the file. The attributesOfItemAtPath: traverseLink: method returns a dictionary containing the specified file’s attributes. The traverseLink: parameter is YES or NO for symbolic links. If the file is a symbolic link and YES is specified, the attributes of the linked-to file are returned; if NO is specified, the attributes of the link itself are returned.

For preexisting files, the attributes dictionary includes information such as the file’s owner, its size, its creation date, and so on. Each attribute in the dictionary can be extracted based on its key, all of which are defined in <Foundation/NSFileManager.h>. For example, NSFileSize is the key for a file’s size.

Program 16.1 shows some basic operations with files. This example assumes you have a file called testfile in your current directory with the following three lines of text:

Click here to view code image

```
This is a test file with some data in it.
Here's another line of data.
And a third.
```

### Program 16.1

Click here to view code image

```
// Basic File operations
// Assumes the existence of a file called "testfile"
// in the current directory

#import <Foundation/Foundation.h>

int main (int argc, const char * argv[]) {
    @autoreleasepool {
        NSString        *fName = @"testfile";
        NSFileManager   *fm;
        NSDictionary    *attr;

        // Need to create an instance of the file manager

        fm = [NSFileManager defaultManager];

        // Let's make sure our test file exists first

        if ([fm fileExistsAtPath: fName] == NO) {
            NSLog(@"File doesn't exist!");
            return 1;
        }

        //now let's make a copy

        if ([fm copyItemAtPath: fName toPath: @"newfile" error: NULL] == NO) {
            NSLog(@"File Copy failed!");
            return 2;
        }

        // Now let's test to see if the two files are equal
```
