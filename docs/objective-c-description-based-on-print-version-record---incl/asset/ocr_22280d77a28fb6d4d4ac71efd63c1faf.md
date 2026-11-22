+   3. Enter the code to add the implementation of the class methods and use the constructor method to create a new Container object and initialize the integer stored internally in that object to 3 (Listing 5.22).

+   4. Save constructor.m.

+   5. Run the constructor.m program. You should see the following: The number is 3

```
```objc
#include <stdio.h>
#include <Foundation/Foundation.h>

@interface Container: NSObject
{
    int number;
}

-(void) setNumber: (int) n;
-(int) intValue;
-(Container*) init: (int) n;
@end

@implementation Container
-(void) setNumber: (int) n
{
    number = n;
}

-(int) intValue
{
    return number;
}

-(Container*) init: (int) n
{
    self = [super init];

    if ( self ) {
        [self setNumber: n];
    }

    return self;
}
@end

int main(void)
{
    Container *object = [[Container new]
        init: 3];
    printf("The number is %i\n", [object
        intValue]);
    return 0;
}
```
```

Listing 5.22 The constructor.m program.