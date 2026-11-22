# Posing: Creating the Base Class

When a class poses as another class, it can function as a stand-in for that class. You tell Objective-C that one class is posing for another, and from then on in your code, Objective-C uses the class that’s posing as the original class, even when you use the original class in your code.

To create the base class for which another class can pose:

+   1. Create a file named class1.m.
+   2. In class1.m, enter the code in Listing 8.11. This code creates the Class1 class.
+   3. In class1.m, add the code to create the print method. (Listing 8.12).
+   4. Save class1.m.
+   5. Create a file named class1.h.
+   6. In class1.h, enter the code in Listing 8.13.
+   7. Save class1.h.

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

Listing 8.11 Starting class.m.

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

Listing 8.12 The class.m program.

```
#include <Foundation/Foundation.h>

@interface Class1: NSObject
-(void) print;
@end
```

Listing 8.13 The class1.h file.