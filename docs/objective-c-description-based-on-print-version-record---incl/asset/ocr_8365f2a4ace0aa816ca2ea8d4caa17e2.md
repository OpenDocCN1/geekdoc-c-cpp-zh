+   3. Add the code to create an object of the Class1 class and verify that the object really is a member of the Class1 class (Listing 6.14).

+   4. Save isMemberOfClass.m.

+   5. Run the isMemberOfClass.m program. You should see the following:
+   c1 is a member of Class1.

```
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

    if ( [c1 isMemberOfClass: [Class1
        class]] == YES )
    {
        printf("c1 is a member of Class1.\n" );
    }

    return 0;
}

Listing 6.14 The isMemberOfClass.m program.
```