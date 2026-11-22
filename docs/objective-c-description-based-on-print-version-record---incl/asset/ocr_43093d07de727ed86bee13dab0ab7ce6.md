```
#import <stdio.h>
#include <foundation/Foundation.h>
#import "Class1.h"

@implementation Class1
.
.
.
@end
```

Listing 8.23 Starting ClassFirst.m.

```
#import <stdio.h>
#include <foundation/Foundation.h>
#import "Class1.h"

@implementation Class1
-(void) print
{
    printf("This is Class 1.\n");
}
@end
```

Listing 8.24 The ClassFirst.m program.

# Protocols: Creating the Class Implementations

Now that you've defined the protocol and used it in the interfaces with two classes, you need to define the implementation of the method in the protocol, here named print.

To define the implementation with protocols:

+   1. Create a new program named ClassFirst.m.
+   2. In ClassFirst.m, enter the code shown in Listing 8.23. This code creates the implementation of Class1.
+   3. Add the code to create the implementation of the print method (Listing 8.24).
+   4. Save ClassFirst.m.
+   5. Create a new program named ClassSecond.m.