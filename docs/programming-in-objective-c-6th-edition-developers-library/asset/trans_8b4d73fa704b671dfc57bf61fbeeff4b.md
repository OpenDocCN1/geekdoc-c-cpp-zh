

```
resultFraction = [aFraction add: bFraction];
```

```
// Subtract argument from receiver
-(Fraction *) subtract: (Fraction *) f;
// Multiply receiver by argument
-(Fraction *) multiply: (Fraction *) f;
// Divide receiver by argument
-(Fraction *) divide: (Fraction *) f;
```

(5.3 + 7i) + (2.7 + 4i) = 8 + 11i

```
- (Complex *) add: (Complex *) complexNum;
```

```
// Simple example to illustrate inheritance

#import <Foundation/Foundation.h>

// ClassA declaration and definition

@interface ClassA: NSObject
{
    int x;
}

-(void) initVar;
@end

@implementation ClassA
- (void) initVar
{
    x = 100;
}
@end

// Class B declaration and definition

@interface ClassB : ClassA
-(void) printVar;
@end

@implementation ClassB
- (void) printVar
{
    NSLog(@"x = %i", x);
}
@end

int main (int argc, char * argv[])
{
    @autoreleasepool {
        ClassB *b = [[ClassB alloc] init];

        [b initVar]; // will use inherited method
        [b printVar]; // reveal value of x;

    }
    return 0;
}
```

warning: 'ClassB' 可能不响应 '-init'

```
@interface Rectangle: NSObject

@property int width, height;
-(int) area;
-(int) perimeter;
@end
```

```
- (void) setWidth: (int) w andHeight: (int) h;
```

```
#import "Rectangle.h"

@implementation Rectangle

@synthesize width, height;

-(void) setWidth: (int) w andHeight: (int) h
{
    width = w;
    height = h;
}

-(int) area
{
    return width * height;
}

-(int) perimeter
{
    return (width + height) * 2;
}

@end
```

```
#import "Rectangle.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Rectangle *myRect = [[Rectangle alloc] init];

        [myRect setWidth: 5 andHeight: 8];

        NSLog (@"Rectangle: w = %i, h = %i", myRect.width, myRect.height);
        NSLog (@"Area = %i, Perimeter = %i", [myRect area],
            [myRect perimeter]);
    }

    return 0;
}
```

```
#import "Square.h"

@implementation Square: Rectangle

-(void) setSide: (int) s
{
    [self setWidth: s andHeight: s];
}

-(int) side
{
    return self.width;
}
@end
```

```
#import "Square.h"
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Square *mySquare = [[Square alloc] init];

        [mySquare setSide: 5];

        NSLog (@"Square s = %i", [mySquare side]);
        NSLog (@"Area = %i, Perimeter = %i",
               [mySquare area], [mySquare perimeter]);
    }

    return 0;
}
```

```
#import <Foundation/Foundation.h>

@interface XYPoint: NSObject

@property int x, y;

-(void) setX: (int) xVal andY: (int) yVal;
@end
```

```
#import <Foundation/Foundation.h>

@class XYPoint;

@interface Rectangle: NSObject

@property int width, height;

- (XYPoint *) origin;
- (void) setOrigin: (XYPoint *) pt;
- (void) setWidth: (int) w andHeight: (int) h;
- (int) area;
- (int) perimeter;

@end
```

```
#import "XYPoint.h"

- (void) setOrigin: (XYPoint *) pt
{
    origin = pt;
}

- (XYPoint *) origin
{
    return origin;
}

@end
```

```
#import <Foundation/Foundation.h>

@interface XYPoint: NSObject

@property int x, y;

-(void) setX: (int) xVal andY: (int) yVal;

@end
```

```
#import "XYPoint.h"

@implementation XYPoint

@synthesize x, y;

-(void) setX: (int) xVal andY: (int) yVal
{
    x = xVal;
    y = yVal;
}

@end
```

```
#import <Foundation/Foundation.h>

@class XYPoint;
@interface Rectangle: NSObject
@property int width, height;

-(XYPoint *) origin;
-(void) setOrigin: (XYPoint *) pt;
-(void) setWidth: (int) w andHeight: (int) h;
-(int) area;
-(int) perimeter;
@end
```

```
#import "Rectangle.h"

@implementation Rectangle
{
    XYPoint *origin;
}

@synthesize width, height;

-(void) setWidth: (int) w andHeight: (int) h
{
    width = w;
    height = h;
}

-(void) setOrigin: (XYPoint *) pt
{
    origin = pt;
}

-(int) area
{
    return width * height;
}

-(int) perimeter
{
    return (width + height) * 2;
}

-(XYPoint *) origin
{
    return origin;
}

@end
```

```
#import "Rectangle.h"
#import "XYPoint.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Rectangle *myRect = [[Rectangle alloc] init];
        XYPoint *myPoint = [[XYPoint alloc] init];

        [myPoint setX: 100 andY: 200];

        [myRect setWidth: 5 andHeight: 8];
        myRect.origin = myPoint;

        NSLog (@"Rectangle w = %i, h = %i", myRect.width, myRect.height);

        NSLog (@"Origin at (%i, %i)", myRect.origin.x, myRect.origin.y);

        NSLog (@"Area = %i, Perimeter = %i",
               [myRect area], [myRect perimeter]);
    }

    return 0;
}
```

```
#import "Rectangle.h"
#import "XYPoint.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Rectangle *myRect = [[Rectangle alloc] init];
        XYPoint   *myPoint = [[XYPoint alloc] init];

        [myPoint setX: 100 andY: 200];

        [myRect setWidth: 5 andHeight: 8];
        myRect.origin = myPoint;

        NSLog (@"Origin at (%i, %i)", myRect.origin.x, myRect.origin.y);

        [myPoint setX: 50 andY: 50];
        NSLog (@"Origin at (%i, %i)", myRect.origin.x, myRect.origin.y);
    }

    return 0;
}
```

```
- (void) setOrigin: (XYPoint *) pt
{
    origin = pt;
}
```

```
- (void) setOrigin: (XYPoint *) pt
{
    if (! origin)
        origin = [[XYPoint alloc] init];
    origin.x = pt.x;
    origin.y = pt.y;
}
```

```
XYPoint *theOrigin = myRect.origin;
theOrigin.x = 200;
theOrigin.y = 300;
```

```
// Overriding Methods

#import <Foundation/Foundation.h>

// ClassA declaration and definition

@interface ClassA: NSObject
{
    int x; // Will be inherited by subclasses
}

-(void) initVar;
@end

////////////////////////////////////////////////
// @implementation ClassA
-(void) initVar
{
    x = 100;
}
@end

// ClassB declaration and definition

@interface ClassB: ClassA
-(void) initVar;
-(void) printVar;
@end

////////////////////////////////////////////////
// @implementation ClassB
-(void) initVar     // added method
{
    x = 200;
}

-(void) printVar
{
    NSLog (@"x = %i", x);
}
@end
////////////////////////////////////////////////
int main (int argc, char * argv[])
{
    @autoreleasepool {
        ClassB *b = [[ClassB alloc] init];

        [b initVar]; // uses overriding method in B
        [b printVar]; // reveal value of x;
    }
    return 0;
}
```

```
#import <Foundation/Foundation.h>

// insert definitions for ClassA and ClassB here

int main (int argc, char * argv[])
{
    @autoreleasepool {
        ClassA *a = [[ClassA alloc] init];
        ClassB *b = [[ClassB alloc] init];

        [a initVar]; // uses ClassA method
        [a printVar]; // reveal value of x;

        [b initVar]; // use overriding ClassB method
        [b printVar]; // reveal value of x;
    }
    return 0;
}
```

warning: 'ClassA' 可能不响应 '-printVar'

```
// ClassA declaration and definition
@interface ClassA: NSObject
{
    int x;
}
- (void) initVar;
@end
```

```
// ClassA declaration and definition

@interface ClassA: NSObject
{
    int x; // Will be inherited by subclasses
}

-(void) initVar;
-(void) printVar;
@end

@implementation ClassA
-(void) initVar
{
    x = 100;
}

-(void) printVar
{
    NSLog (@"x = %i", x);
}

@end
```

```
int fillColor; // 32-bit color
BOOL filled; // Is the object filled?
int lineColor; // 32-bit line color
```

```
- (BOOL) containsPoint: (XYPoint *) aPoint;
```

```
Rectangle *myRect = [[Rectangle alloc] init];
[myRect setWidth: 10 andHeight: 3 ];
[myRect draw];
```

```
// Interface file for Complex class

#import <Foundation/Foundation.h>

@interface Complex: NSObject

@property double real, imaginary;
- (void) print;
- (void) setReal: (double) a andImaginary: (double) b;
-(Complex *) add: (Complex *) f;

@end
```

