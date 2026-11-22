# Creating an Object

In this task, you'll start creating objects. Here, you'll simply create a class with an empty @interface section (while indicating that the class is derived from the NSObject class) and an empty @implementation section:

```
@interface FirstClass : NSObject
@end

@implementation FirstClass
@end
```

You'll create an object by passing the class the new message and then display the message “Object created.” as shown here:

```
FirstClass *object = [FirstClass new];
printf(“Object created.\n”);
return 0;
```

# To create an object:

+   1. Create a new program named object.m.
+   2. In object.m, enter the code shown in Listing 5.5.
+      This code creates the FirstClass class.
+   3. Add the code to create the new object of the FirstClass class and display a message indicating that the object has been created (Listing 5.6).
+   4. Save object.m.
+   5. Run the object.m program (disregard the warning about not using the variable “object” when you compile the code).
+      You should see the following:
+      Object created.

```
#include <stdio.h>
#include <Foundation/Foundation.h>
@interface FirstClass : NSObject
@end
@implementation FirstClass
@end
.
.
.
```

Listing 5.5 Starting object.m.

```
#include <stdio.h>
#include <Foundation/Foundation.h>
@interface FirstClass : NSObject
@end
@implementation FirstClass
@end
int main(void)
{
FirstClass *object = [FirstClass new];
printf("Object created.\n");
return 0;
}
```

Listing 5.6 The object.m program.