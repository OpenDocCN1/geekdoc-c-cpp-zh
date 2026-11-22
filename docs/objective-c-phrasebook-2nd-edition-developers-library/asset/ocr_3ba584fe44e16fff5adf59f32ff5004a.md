Note: This is an example of thoughtless software design. A better solution would have been to store the delegate in the *thread dictionary* (see Chapter 14). If you are ever in the position of making similar changes to a singleton class, consider this approach, or simply retain the extra parameter for a callback. Don't require invasive changes to existing code to support your new interfaces.

If you use the old, deprecated methods on the file manager, it is thread safe with the singleton. If you are not calling any methods that send delegate messages, it is also safe to use the singleton. This is unfortunate, because it means you may need to create a new NSFileManager instance when you copy a file, even if you already have a pointer to the singleton instance.

# Getting File Attributes

```
NSFileManager *fm = [NSFileManager defaultManager
];
NSDictionary *attrs =
    [fm attributesOfItemAtPath: @"FileAttributes.m"
                     error: NULL];
NSString *fileType = [attrs objectForKey:
                        NSFileType];
NSNumber *creator =
            [attrs objectForKey: NSFileFsCreatorCode];
```

From: fileAttributes.m