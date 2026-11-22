# Incrementing an Object's Retain Count

You can increment the retain count of an object yourself by sending it a retain message. In this task, you'll increment the retain counts of two objects and then verify that the retain counts were indeed incremented.

To increment the retain count:

+   1. Create a new program named incrementcount.m.
+   2. In incrementcount.m, enter the code shown in Listing 10.5.
+   This code creates the two test objects and displays their retain counts.

```
#import <Foundation/Foundation.h>
#import <stdio.h>

@interface Class1: NSObject
@end

@implementation Class1
@end

int main(void)
{
    Class1 *object1 = [[Class1 alloc]
                       init];
    Class1 *object2 = [[Class1 alloc]
                       init];

    printf("object1 retain count: %u\n",
           [object1 retainCount]);
    printf("object2 retain count: %u\n",
           [object2 retainCount]);

    .
    .
    .
}
```

Listing 10.5 Starting Incrementcount.m.