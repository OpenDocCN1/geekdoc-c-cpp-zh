# Categories: Creating the Base Class

In this task, you'll create a base class that you'll extend in the next task using categories. You'll create a class named Class1 that contains a method named print. Here's what the print method looks like: it just prints the message “This is Class 1!”

```
-(void) print
{
    printf("This is Class 1.\n");
}
```

**To create the base class that will be extended:**

+   1. Create a program named class1.m.
+   2. In class1.m, enter the code in Listing 8.1. This code creates the Class1 class.
+   3. In class1.m, add the code to create the print method. (Listing 8.2).
+   4. Save class1.m.
+   5. Create a header file named class1.h.
+   6. In class1.h, enter the code shown in Listing 8.3.
+   7. Save class1.h.
+   Now you're ready to extend the class.

```
#import <stdio.h>
#include <Foundation/Foundation.h>
#import "Class1.h"

@implementation Class1
.
.
.
@end
```

Listing 8.1 Starting class1.m.

```
#import <stdio.h>
#include <Foundation/Foundation.h>
#import "Class1.h"

@implementation Class1

-(void) print
{
    printf("This is Class 1.\n");
}

@end
```

Listing 8.2 The class1.m program.

```
#include <Foundation/Foundation.h>

@interface Class1: NSObject
-(void) print;
@end
```

Listing 8.3 The class1.h file.