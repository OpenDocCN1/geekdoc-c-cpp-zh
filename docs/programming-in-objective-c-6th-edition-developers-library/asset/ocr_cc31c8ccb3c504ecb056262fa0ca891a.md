```
if ([fm contentsEqualAtPath: fName andPath: @"newfile"] == NO) {
    NSLog(@"Files are Not Equal!");
    return 3;
}

// Now let's rename the copy

if ([fm moveItemAtPath: @"newfile" toPath: @"newfile2"
    error: NULL] == NO) {
    NSLog(@"File rename Failed");
    return 4;
}

// get the size of the newfile2

if ((attr = [fm attributesOfItemAtPath: @"newfile2" error: NULL])
    == nil) {
    NSLog(@"Couldn't get file attributes!");
    return 5;
}

NSLog(@"File size is %llu bytes",
    [[attr objectForKey: NSFileSize] unsignedLongLongValue]);

// And finally, let's delete the original file

if ([fm removeItemAtPath: fName error: NULL] == NO) {
    NSLog(@"file removal failed");
    return 6;
}

NSLog(@"All operations were successful");

// Display the contents of the newly created file

NSLog(@"%@", [NSString stringWithContentsOfFile:
    @"newfile2" encoding:NSUTF8StringEncoding error:NULL]);

return 0;
}
```

# Program 16.1 Output

Click here to view code image

```
File size is 84 bytes
All operations were successful!

This is a test file with some data in it.
Here's another line of data.
And a third.
```

The program first tests whether `testfile` exists. If it does, it makes a copy of it and then tests the two files for equality. Experienced UNIX users should note that you can't move or copy a file into a directory simply by specifying the destination directory for the