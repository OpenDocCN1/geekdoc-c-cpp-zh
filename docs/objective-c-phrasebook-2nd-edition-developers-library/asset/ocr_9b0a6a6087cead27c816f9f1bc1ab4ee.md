# Enforcing the Singleton Pattern

```
@implementation Singleton
static Singleton *sharedInstance;
*
* (void)initialize
{
    if ([Singleton class] == self)
    {
        sharedInstance = [self new];
    }
}
*(Singletons*)sharedInstance
* return sharedInstance;
*
*(id)allocWithZone:(NSZone*)aZone
{
    if (sharedInstance &&
        [Singleton class] == self)
    {
        [NSException raise:NSGenericException
            format: @"May not create more than
            one instance of singleton."];
    }
}

return [super allocWithZone: aZone];
}

@end
```

From: singleton.m

Singletons are the object-oriented version of global variables. A singleton class only has one instance. There are lots of these in Objective-C, but they all follow the same general pattern.

The example at the start of this section is a skeleton class that only permits a single instance of itself to be created. This follows the convention of returning the singleton instance