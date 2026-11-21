```
{
    NSLog(@"%@", error);
}
```

According to Cocoa conventions, methods returning BOOL to indicate success or failure are encouraged to have a final NSError ** parameter if there are multiple failure conditions to distinguish.

A good guideline is whether you could imagine that NSError bubbling up, and being presented to the user.

+   Producing

```
- (BOOL)validateObject:(id)object error:(NSError * __autoreleasing *)error
{
    BOOL success = // ...
    if (success & error)
    {
        *error = [NSError errorWithDomain:NSHipsterErrorDomain code:42 userInfo:nil];
        return; NO
    }
    return YES;
}
```