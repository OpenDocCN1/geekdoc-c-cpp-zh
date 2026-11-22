You can then refer to the value of integer as *pointer like this:

```
#include <stdio.h>
int main(){
 int integer, *pointer;
 integer = 1;
 pointer = &integer;
 *pointer = 2;
 printf(
 "The value of the integer is: %i",
 *pointer);
 return 0;
}
```

Pointers are very important in Objective-C because you use them to create objects. For example, text strings in Objective-C are usually NSString objects (the “NS” part stands for NeXTStep, the name of the organization that originally created these objects). To create a text string in Objective-C, you create a pointer to a NSString object. You can pass that object the message cString to have it return a C-style string that printf() can print:

```
#include <stdio.h>
#include <Foundation/Foundation.h>
int main(void){
 NSString *helloString =
 @”Hello there.”;
 printf(“%s”, [helloString cString]);
 return 0;
}
```

+   ✓ **Tip**
+   
+   ■ Here's an important point: To create objects of any class that begins with NS, you must include the Objective-C Foundation header file (the #include <Foundation/Foundation.h> line in the code here).