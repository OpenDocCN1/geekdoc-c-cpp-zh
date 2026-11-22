# # Verifying That an Object Supports a Method

In Objective-C, objects can support methods. But how do you know if a particular object supports a particular method? To check whether an object supports a method, you can use the `respondsToSelector:` function.

To check whether an object will respond to a specific message:

+   1. Create a new program named responds.m.

+   2. In responds.m, enter the code shown in Listing 6.17. This code creates the Class1 class that has a method named print.

+   3. Enter the code to check whether an object of Class1 supports a method named print. (Listing 6.18).

+   4. Save responds.m.

+   5. Run the responds.m program. You should see the following: cl has a print method.

```
```objective-c
#import <stdio.h>
#include <Foundation/Foundation.h>

@interface Class1: NSObject
-(void) print;
@end

@implementation Class1
-(void) print
{
    printf("This is Class 1.\n");
}
@end

.
.
.
```
```

Listing 6.17 Starting responds.m.

```
```objective-c
#import <stdio.h>
#include <Foundation/Foundation.h>

@interface Class1: NSObject
-(void) print;
@end

@implementation Class1
-(void) print
{
    printf("This is Class 1.\n");
}
@end

int main(void)
{
    Class1 *c1 = [Class1 new];

    if ([c1 respondsToSelector:
        @selector(print)] == YES ) {
        printf("c1 has a print method.\n");
    }

    return 0;
}
```
```

Listing 6.18 The responds.m program.