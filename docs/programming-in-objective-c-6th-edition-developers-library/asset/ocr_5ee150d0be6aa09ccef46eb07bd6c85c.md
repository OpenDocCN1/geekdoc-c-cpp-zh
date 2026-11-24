```
[fm fileExistsAtPath: dest isDirectory: &isDir];

if (isDir == YES)
    dest = [dest stringByAppendingPathComponent:
            [source lastPathComponent]];

// Remove the destination file if it already exists
[fm removeItemAtPath: dest error: NULL];

// Okay, time to perform the copy
if ([fm copyItemPath: source toPath: dest error: NULL] == NO) {
    NSLog(@"Copy failed!");
    return 3;
}

NSLog(@"Copy of %@ to %@ succeeded!", source, dest);
}
return 0;
}
```