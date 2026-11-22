And you can implement print another way
for Class2:

```
#import <stdio.h>
#include <Foundation/Foundation.h>
#import "Class1.h"
#import "Class2.h"

@implementation Class2
-(void) print
{
    printf("This is Class 2.\n");
}
@end
```

Then you can create objects of Class1 and
Class1 and call each of their print methods
like this:

```
#import <stdio.h>
#import "Class1.h"
#import "Class2.h"

int main(void) {
    Class1 *c1 = [Class1 new];
    [c1 print];

    Class2 *c2 = [Class2 new];
    [c2 print];

    return 0;
}
```

And each of these print methods will be dif-
ferent, so although there was only one proto-
col, there are two different implementations.

Protocols let you define the interface of a
method in this way. Although Objective-C has
no true multiple inheritance capability, you
can use multiple protocols (not classes) as the
basis for derived classes. The protocols say
what methods you're including and specify
their return types, but it's up to you to imple-
ment those methods in the derived classes.
That's as close as Objective-C gets to multiple
inheritance (in true multiple inheritance, you
can derive a class from multiple base classes).