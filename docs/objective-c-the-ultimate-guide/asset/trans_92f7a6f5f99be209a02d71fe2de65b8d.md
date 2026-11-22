

## Simple Block Declaration Syntax

```
returntype (^block_Name)(argument_Type);
```

## Implementation of a Simple Block

```
returntype (^block_Name)(argument_Type) = ^ {
};
```

Here's an easy example:

```
void (^simpleBlock)(void) = ^{
    NSLog(@"This is block");
};
```

## BLOCKS TAKE ARGUMENTS AND RETURN VALUES

Blocks, like methods and functions, can take arguments and return values.

Here's a simple example of creating and running a block with parameters and return values.

```
double (^multiplyTwoValues)(double, double) =
    ^(double firstValue, double secondValue) {
        return firstValue * secondValue;
    };

double result = multiplyTwoValues(12, 41);
NSLog(@"Result is %f", result);
```

## BLOCKS USING THE TYPE DEFINITIONS

Here's an easy example of using typedef in a block. Please remember that this sample does not yet operate with the online compiler. To execute the same, use Xcode.

```
#import <Foundation/Foundation.h>

typedef void (^CompletionBlock)();
@interface SampleClass:NSObject
- (void)performActionWithCompletion:(CompletionBlock)completionBlock;
@end
```

```
@implementation SampleClass
- (void)performActionWithCompletion:(CompletionBlock)completionBlock {
    NSLog(@"ActionPerformed");
    completionBlock();
}
@end
```

```
int main() {
    /* my first program in the Objective-C */
    SampleClass *sampleClass = [[SampleClass alloc] init];
    [sampleClass performActionWithCompletion:^{
        NSLog(@"The Completion is called to intimate action is performed");
    }];
    return 0;
}
```

## NUMBERS IN OBJECTIVE-C

To preserve fundamental data types such as int, float, and bool in object form in the Objective-C programming language.

The following table lists the most significant Objective-C methods for dealing with NSNumber.

| Sr. No. | Method and Description |
|---|---|
| 1 | + (NSNumber *)numberWithBool:(BOOL)value 使用提供的值作为BOOL创建并返回NSNumber对象。 |
| 2 | + (NSNumber *)numberWithChar:(char)value 使用指定的值作为有符号char创建并返回NSNumber对象。 |
| 3 | + (NSNumber *)numberWithDouble:(double)value 使用指定的值作为double创建并返回NSNumber对象。 |
| 4 | + (NSNumber *)numberWithFloat:(float)value 使用指定的值作为float创建并返回NSNumber对象。 |
| 5 | + (NSNumber *)numberWithInt:(int)value<br>使用指定的值作为有符号int创建并返回NSNumber对象。 |
| 6 | + (NSNumber *)numberWithInteger:(NSInteger)value<br>使用提供的值（视为NSInteger）创建并返回NSNumber对象。 |
| 7 | – (BOOL)boolValue<br>以BOOL形式返回接收者的值。 |
| 8 | – (char)charValue<br>以char形式返回接收者的值。 |
| 9 | – (double)doubleValue<br>以double形式返回接收者的值。 |
| 10 | – (float)floatValue<br>以float形式返回接收者的值。 |
| 11 | – (NSInteger)integerValue<br>以NSInteger形式返回接收者的值。 |
| 12 | – (int)intValue<br>以int形式返回接收者的值。 |
| 13 | – (NSString *)stringValue<br>以人类可读字符串形式返回接收者的值。 |

Here's a basic example of using NSNumber to multiply two numbers and return the result.

```
#import <Foundation/Foundation.h>

@interface SampleClass:NSObject
- (NSNumber *)multiplyA:(NSNumber *)a withB:(NSNumber *)b;
@end
```

```
@implementation SampleClass
- (NSNumber *)multiplyA:(NSNumber *)a withB:(NSNumber *)b {
    float number1 = [a floatValue];
    float number2 = [b floatValue];
    float product = number1 * number2;
    NSNumber *result = [NSNumber numberWithFloat:product];
    return result;
}
@end
```

```
int main() {
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];

    SampleClass *sampleClass = [[SampleClass alloc] init];
    NSNumber *a = [NSNumber numberWithFloat:10.5];
    NSNumber *b = [NSNumber numberWithFloat:10.0];
    NSNumber *result = [SampleClass multiplyA:a withB:b];
    NSString *resultString = [result stringValue];
    NSLog(@"Product is %@", resultString);
    [pool drain];
    return 0;
}
```

## ARRAYS IN OBJECTIVE-C

The array data structure in the Objective-C programming language may hold a fixed-size sequential collection of the elements of the same type. A collection of data is stored in an array, although it is generally more convenient to conceive an array as a collection of variables of the same type.

Instead of defining individual variables like number0, number1,..., and number99, we define one array variable like numbers and use numbers[0], numbers[1],..., and numbers[99] to represent individual variables. An index is used to access a specific element in an array.

All arrays are made up of contiguous memory locations. The first element refers to the lowest address, while the last element corresponds to the highest address.

| 第一个元素 | | | | 最后一个元素 |
|---|---|---|---|---|
| Number[0] | Number[1] | Number[2] | Number[3] | ...... |

Array in Objective-C.

## DECLARING ARRAYS

In Objective-C, a programmer defines an array by describing the kind of elements and the quantity of elements needed by the array as follows:

```
type array_Name [ array_Size ];
```

This is referred to as a single-dimensional array. The arraySize constant must be bigger than zero, and the type can be any acceptable Objective-C data type. For example, to declare a 10-element array of type double named balance, use the following statement:

```
double balance[20];
```

Balance is now a variable array that can store up to ten double numbers.

## ARRAYS INITIALIZATION

In Objective-C, we may initialize an array one by one or with a single line, as seen below.

```
double balance[5] = {2000.0, 3.0, 4.4, 19.0, 56.0};
```

The number of values between the braces { } cannot exceed the number of items declared for the array between the square brackets [ ]. The following is an example of assigning a single array element.

If the array size is not specified, an array only large enough to accommodate the initialization is generated. As a result, if we write:

```
double balance[] = {2000.0, 3.0, 4.4, 19.0, 56.0};
```

We will construct the same array as in the previous example.

```
balance[4] = 56.0;
```

The preceding statement assigns a value of 56.0 to the array's fifth member. Because all arrays have 0 as the index of their first element, also known as the base index, the array with the fourth index will be the fifth, that is, the last element.

## ACCESSING ARRAY ELEMENTS

The array name is indexed to find an element. This is accomplished by following the array name with the element's index enclosed in square brackets. As an example,

```
double salary = balance[8];
```

The above code will choose the 9th member from the array and assign its value to the salary variable. The following is an example that employs all three concepts mentioned earlier: declaration, assignment, and array access.

```
#import <Foundation/Foundation.h>

int main() {
    int nm[10]; /* nm is an array of 10 integers */
    int x, y;

    /* initialize elements of array nm to 0 */
    for (x = 0; x < 10; x++) {
        nm[x] = x + 100; /* set element at location x to x + 100 */
    }

    /* output each array element's value */
    for (y = 0; y < 10; y++) {
        NSLog(@"The Element[%d] = %d\n", y, nm[y]);
    }

    return 0;
}
```

## ARRAYS IN OBJECTIVE-C IN DEPTH

Arrays are vital in Objective-C and require a lot more information. The following are a few key array ideas that any Objective-C developer should understand:

| Sr. No. | Concept and Description |
| :--- | :--- |
| 1 | 多维数组 Objective-C支持多维数组。二维数组是最基本的多维数组类型。 |
| 2 | 将数组传递给函数 我们可以通过提供不带索引的数组名，将数组指针传递给方法。 |
| 3 | 从函数返回数组 Objective-C中的函数可以返回数组。 |
| 4 | 数组指针 通过仅指定不带任何索引的数组名，我们可以生成对数组第一个元素的引用。 |

