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

    printf("object1 retain count: %i\n",
    [object1 retainCount]);
    printf("object2 retain count: %i\n",
    [object2 retainCount]);

    [object1 retain];
    [object1 retain];
    [object2 retain];

    printf("object1 retain count: %i\n",
    [object1 retainCount]);
    printf("object2 retain count: %i\n",
    [object2 retainCount]);

    return 0;
}
```

Listing 10.6 The incrementcount.m program.

+   3. Add the code to increment the retain counts and display the results
+   (Listing 10.6).
+   
+   4. Save incrementcount.m.
+   
+   5. Run the incrementcount.m program.
+   You should see the following:
+   object1 retain count: 1
+   object2 retain count: 1
+   object1 retain count: 3
+   object2 retain count: 2