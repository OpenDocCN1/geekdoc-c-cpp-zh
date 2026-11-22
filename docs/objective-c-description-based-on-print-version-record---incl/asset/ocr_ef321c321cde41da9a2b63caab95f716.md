```
#include "container.h"
#include <stdio.h>
#include <Foundation/Foundation.h>

int main(void)
{
    Container *object = [Container new];
    object setNumber: 5];
    printf("The number is %i\n",
           object intValue]);
    return 0;
}
```

Listing 5.47 The main.m program.

```
#include <Foundation/Foundation.h>
@interface Container: NSObject
{
    int number;
}
-(void) setNumber: (int) n;
-(int) intValue;
@end
```

Listing 5.48 The container.h file.

# Linking Multiple Files

You can link together multiple files to create a single executable file. You simply need to modify your make file (GNUmakefile) to list all the .m files, like this:

```
include $(GNUSTEP_MAKEFILES)/common.make

TOOL_NAME = main
main_OBJC_FILES = main.m container.m

include $(GNUSTEP_MAKEFILES)/tool.make
```

In this task, you'll create an executable file based on three files: main.m, container.h, and container.m.

# To link multiple files:

+   1. Create a new program named main.m.
+   2. In main.m, enter the code shown in Listing 5.17.
+   3. Save main.m.
+   4. Create a new file named container.h.
+   5. In container.h, enter the code shown in Listing 5.18.
+   6. Save container.h.
+   7. Create a new file named container.m.

continues on next page