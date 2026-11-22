# # Checking Whether Objects Support a Method

Besides checking whether an object supports a particular method, you can check whether a class will create objects that support a particular method. To do that, you use the instancesRespondToSelector method.

# ## To verify that a class creates objects that support a particular method:

+   1. Create a new program named instances.m.
+   2. In instances.m, enter the code shown in Listing 6.19.
+   This code creates the Class1 class that supports the print method.
+   3. Add the code to check whether objects created from the Class1 class will support the print method (Listing 6.20).
+   4. Save instances.m.
+   5. Run the instances.m program.
+   You should see the following:
+   Class1 objects have a print method

```
#import <stdio.h>
#include <Foundation/Foundation.h>

@interface Class1: NSObject
-(void) print;
@end

@implementation Class1
-(void) print
{
    printf("This is Class 1\n");
}
@end
.
```

Listing 6.19 Starting Instances.m.

```
#import <stdio.h>
#include <Foundation/Foundation.h>

@interface Class1: NSObject
-(void) print;
@end

@implementation Class1
-(void) print
{
    printf("This is Class 1\n");
}
@end

int main(void)
{
    if ([Class1 instancesRespondToSelector:
        @selector(print)] == YES ) {
        printf(
        "Class1 objects have a print method\n"
        );
    }

    return 0;
}
```

Listing 6.20 The instances.m program.