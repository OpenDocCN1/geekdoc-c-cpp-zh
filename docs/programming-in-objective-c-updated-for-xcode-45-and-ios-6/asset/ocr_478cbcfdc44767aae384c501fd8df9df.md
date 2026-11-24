# Chapter 16: Working with Files

```
while ( (path = [dirEnum nextObject]) != nil )
    NSLog (@"%@", path);

// Another way to enumerate a directory
dirArray = [fm directoryContentsAtPath:
            [fm currentDirectoryPath]];
NSLog (@"contents using directoryContentsAtPath:");

for ( path in dirArray )
    NSLog (@"%@", path);

[pool drain];
return 0;
}
```

# Program 16.4 Output

Contents of /Users/stevekochian/mysrc/ch16:
a.out
dir1.m
dir2.m
file1.m
newdir
newdir/file1.m
output
path
testfile

Contents using directoryContentsAtPath:
a.out
dir1.m
dir2.m
file1.m
newdir
path.m
testfile

Let's take a closer look at the following code sequence:

```
dirEnum = [fm enumeratorAtPath: path];

NSLog (@"contents of %@", path);

while ( (path = [dirEnum nextObject]) != nil )
    NSLog (@"%@", path);
```