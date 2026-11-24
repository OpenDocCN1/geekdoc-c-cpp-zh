

```
// More arithmetic expressions

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int   a = 25;
        int   b = 2;
        float c = 25.0;
        float d = 2.0;

        NSLog (@"6 + a / 5 * b = %i", 6 + a / 5 * b);
        NSLog (@"a / b * b = %i", a / b * b);
        NSLog (@"c / d * d = %f", c / d * d);
        NSLog (@"-a = %i", -a);
    }

    return 0;
}
```

```
// The modulus operator

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int a = 25, b = 5, c = 10, d = 7;

        NSLog (@"a %% b = %i", a % b);
        NSLog (@"a %% c = %i", a % c);
        NSLog (@"a %% d = %i", a % d);
        NSLog (@"a / d * d + a %% d = %i", a / d * d + a % d);
    }

    return 0;
}
```

```
// Basic conversions in Objective-C

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        float   f1 = 123.125, f2;
        int     i1, i2 = -150;

        i1 = f1;  // floating to integer conversion
        NSLog(@"%f assigned to an int produces %i", f1, i1);

        f1 = i2;  // integer to floating conversion
        NSLog(@"%i assigned to a float produces %f", i2, f1);

        f1 = i2 / 100;  // integer divided by integer
        NSLog(@"%i divided by 100 produces %f", i2, f1);

        f2 = i2 / 100.0;  // integer divided by a float
        NSLog(@"%i divided by 100.0 produces %f", i2, f2);

        f2 = (float) i2 / 100;  // type cast operator
        NSLog(@"(float) %i divided by 100 produces %f", i2, f2);
    }
    return 0;
}
```

123.125000 赋给 int 产生 123
-150 赋给 float 产生 -150.000000
-150 除以 100 产生 -1.000000
-150 除以 100.0 产生 -1.500000
(float) -150 除以 100 产生 -1.500000

```
f2 = (float) i2 / 100; // type cast operator
```

```
id myNumber;
Fraction *myFraction;
...
myFraction = (Fraction *) myNumber;
```

```
// Implement a Calculator class

#import <Foundation/Foundation.h>

@interface Calculator: NSObject

// accumulator methods
- (void) setAccumulator: (double) value;
- (void) clear;
- (double) accumulator;

// arithmetic methods
- (void) add: (double) value;
- (void) subtract: (double) value;
- (void) multiply: (double) value;
- (void) divide: (double) value;
@end

@implementation Calculator
{
    double accumulator;
}

- (void) setAccumulator: (double) value
{
    accumulator = value;
}
- (void) clear
{
    accumulator = 0;
}
```

```
- (double) accumulator
{
    return accumulator;
}

- (void) add: (double) value
{
    accumulator += value;
}

- (void) subtract: (double) value
{
    accumulator -= value;
}

- (void) multiply: (double) value
{
    accumulator *= value;
}

- (void) divide: (double) value
{
    accumulator /= value;
}

@end

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Calculator *deskCalc = [[Calculator alloc] init];
        [deskCalc setAccumulator: 100.0];
        [deskCalc add: 200.];
        [deskCalc divide: 15.0];
        [deskCalc subtract: 10.0];
        [deskCalc multiply: 5];
        NSLog (@"The result is %g", [deskCalc accumulator]);
    }
    return 0;
}
```

```
123.456       0x10.5      0X0G1
0001          0xFFFFF     123L
0Xab05        0L          -597.25
123.5e2       .0001       +12
98.6F         98.7U       17777s
0996          -12E-12     07777
1234uL        1.2Fe-7     15,000
1.234L        197u        100U
0XABCDEFL     0xabcu      +123
```

```
#import <Foundation/Foundation.h>
int main (int argc, char * argv[])
{
    @autoreleasepool {
        char c, d;
        c = 'd';
        d = c;
        NSLog (@"d = %c", d);
    }
    return 0;
}
```

```
-(void) setReal: (double) a;
-(void) setImaginary: (double) b;
-(void) print; // display as a + bi
-(double) real;
-(double) imaginary;
```

```objective-c
@interface Rectangle: NSObject
-(void) setWidth: (int) w;
-(void) setHeight: (int) h;
-(int) width;
-(int) height;
-(int) area;
-(int) perimeter;
@end
```

```
- (double) changeSign; // change sign of accumulator
- (double) reciprocal; // 1/accumulator
- (double) xSquared; // accumulator squared
```

```
- (double) memoryClear; // clear memory
- (double) memoryStore; // set memory to accumulator
- (double) memoryRecall; // set accumulator to memory
- (double) memoryAdd: (double) value; // add value into memory
- (double) memorySubtract: (double) value; // subtract value from memory
```

```
// Program to calculate the eighth triangular number

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int triangularNumber;

        triangularNumber = 1 + 2 + 3 + 4 + 5 + 6 + 7 + 8;

        NSLog (@"The eighth triangular number is %i", triangularNumber);
    }

    return 0;
}
```

第八个三角数是 36

```objectivec
// Program to calculate the 200th triangular number
// Introduction of the for statement
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int n, triangularNumber;

        triangularNumber = 0;

        for ( n = 1; n <= 200; n = n + 1 )
            triangularNumber += n;

        NSLog (@"The 200th triangular number is %i", triangularNumber);
    }

    return 0;
}
```

第 200 个三角数是 20100

```
for ( init_expression; loop_condition; loop_expression )
program statement.
```

```
// Program to generate a table of triangular numbers

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int n, triangularNumber;

        NSLog (@"TABLE OF TRIANGULAR NUMBERS");
        NSLog (@" n Sum from 1 to n");
        NSLog (@"-- -----------------");

        triangularNumber = 0;

        for ( n = 1; n <= 10; ++n ) {
            triangularNumber += n;
            NSLog (@" %i              %i", n, triangularNumber);
        }
    }

    return 0;
}
```

## 三角数表

| n | 1 到 n 的和 |
|---|---|
| 1 | 1 |
| 2 | 3 |
| 3 | 6 |
| 4 | 10 |
| 5 | 15 |
| 6 | 21 |
| 7 | 28 |
| 8 | 36 |
| 9 | 45 |
| 10 | 55 |

```
for ( n = 1; n <= 10; ++n )
{
    triangularNumber += n;
    NSLog (@" %i %i", n, triangularNumber);
}
```

```
bean_counter = bean_counter - 1
```

```
NSLog(@"%2i %i", n, triangularNumber);
```

## 三角数表

| n | 1 到 n 的和 |
|---|---|
| 1 | 1 |
| 2 | 3 |
| 3 | 6 |
| 4 | 10 |
| 5 | 15 |
| 6 | 21 |
| 7 | 28 |
| 8 | 36 |
| 9 | 45 |
| 10 | 55 |

```
// Program to calculate triangular number based on user input

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int n, number, triangularNumber;

        NSLog (@"What triangular number do you want? ");
        scanf ("%i", &number);

        triangularNumber = 0;

        for ( n = 1; n <= number; ++n )
            triangularNumber += n;

        NSLog (@"Triangular number %i is %i\n", number, triangularNumber);
    }

    return 0;
}
```

你想要哪个三角数？

100

三角数 100 是 5050

```
// Program to calculate multiple triangular numbers

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int n, number, triangularNumber, counter;

        for ( counter = 1; counter <= 5; ++counter ) {
            NSLog (@"What triangular number do you want?");
            scanf ("%i", &number);

            triangularNumber = 0;

            for ( n = 1; n <= number; ++n )
                triangularNumber += n;

            NSLog (@"Triangular number %i is %i", number, triangularNumber);
        }
    }

    return 0;
}
```

你想要哪个三角数？
12
三角数 12 是 78

你想要哪个三角数？
25
三角数 25 是 325

你想要哪个三角数？
50
三角数 50 是 1275

你想要哪个三角数？
75
三角数 75 是 2850

你想要哪个三角数？
83
三角数 83 是 3486

