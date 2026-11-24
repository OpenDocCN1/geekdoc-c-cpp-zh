```
```objective-c
@interface Square: NSObject
- (instancetype) initWithSide: (int) s;
- (void) setSide: (int) s;
- (int) side;
- (int) area;
- (int) perimeter;
@end

#import "Rectangle.h"
@implementation Square
{
    Rectangle *rect;
}
// Insert Square methods here
...
@end
```
```