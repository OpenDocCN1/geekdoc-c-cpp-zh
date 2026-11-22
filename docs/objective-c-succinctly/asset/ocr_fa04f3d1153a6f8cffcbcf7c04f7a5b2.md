```
NSLog(@"%@", [discoveryOne captain].name);

Person *dave = [[Person alloc] init];
dave.name = @"Dave";
// This will NOT work because the property is still read-only.
// [discoveryOne setCaptain:dave];
}
return 0;
}
```

# Private Methods

Another common use case for extensions is for declaring private methods. In the previous chapter, we saw how private methods can be declared by simply adding them anywhere in the implementation file. But, prior to Xcode 4.3, this was not the case. The canonical way to create a private method was to forward-declare it using a class extension. Let's take a look at this by slightly altering the **Ship** header from the previous example:

```
// Ship.h
#import <Foundation/Foundation.h>

@interface Ship : NSObject

- (void)shoot;

@end
```

Next, we're going to recreate the example we used when we discussed private methods in the **Methods** chapter. Instead of simply adding the private **prepareToShoot** method to the implementation, we need to forward-declare it in a class extension.

```
// Ship.m
#import "Ship.h"

// The class extension.
@interface Ship()

- (void)prepareToShoot;

@end

// The rest of the implementation.
@implementation Ship {
    BOOL _gunIsReady;
}

- (void)shoot {
    if (!_gunIsReady) {
        [self prepareToShoot];
```