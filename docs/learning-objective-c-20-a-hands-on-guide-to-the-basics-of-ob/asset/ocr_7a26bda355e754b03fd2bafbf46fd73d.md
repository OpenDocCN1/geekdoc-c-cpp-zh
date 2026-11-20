```
29             }
30         }
31
32         for ( NSString* path in pathsToList )
33         {
34             if ( [fileManager fileExistsAtPath: path
35                 isDirectory: &isDirectory ] )
36             {
37                 if ( isDirectory ) // List the files in the directory
38                 {
39                     NSArray * directoryContents =
40                         [fileManager contentsOfDirectoryAtPath: path
41                         error: NULL];
42
43                     for ( NSString* contentPath in directoryContents )
44                     {
45                         printf( "%s\n", [contentPath UTF8String] );
46                     }
47                 }
48                 else // It's a file, just list it
49                 {
50                     printf( "%s\n", [path UTF8String] );
51                 }
52             }
53             else // Oops, no file or directory with that name
54             {
55                 printf( "myLs: %s: No such file or directory\n",
56                     [path UTF8String]);
57             }
58         }
59         [pool drain];
60         return 0;
61     }
```

argv is a C array not an object, so myLs must use a regular for loop (starting on Line 25) to convert any arguments into NSString objects and store them in an NSMutableArray. pathsToList and directoryContents are NSMutableArray instances, so the program can use the for ... in syntax to loop through them (Lines 32 and 42).

The NSFileManager method fileExistsAtPath:isDirectory (Line 34) is interesting. Its second method is typed BOOL * (pointer to BOOL). The second argument must be the address of a BOOL declared in the method's caller. This is because the method needs to return two BOOL values, one for whether there is an entry at the specified path, and another for whether the entry is a directory. It returns the first BOOL as the return value of the method. It returns the second BOOL by setting the value of the BOOL variable whose address is passed in as the second argument.