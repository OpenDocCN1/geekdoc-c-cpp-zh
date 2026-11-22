| Sr. No. | Method and Description |
|---|---|
| 5 | + (NSNumber *)numberWithInt:(int)value<br>Creates and returns an NSNumber object with the specified value as a signed int. |
| 6 | + (NSNumber *)numberWithInteger:(NSInteger)value<br>Creates and returns an NSNumber object with the supplied value, treated as an NSInteger. |
| 7 | – (BOOL)boolValue<br>Returns receiver's value as a BOOL. |
| 8 | – (char)charValue<br>Returns receiver's value as a char. |
| 9 | – (double)doubleValue<br>Returns receiver's value as a double. |
| 10 | – (float)floatValue<br>Returns receiver's value as a float. |
| 11 | – (NSNumber*)integerValue<br>Returns receiver's value as an NSInteger. |
| 12 | – (int)intValue<br>Returns receiver's value as an int. |
| 13 | – (NSString *)stringValue<br>Returns receiver's value as a human-readable string. |

Here's a basic example of using NSNumber to multiply two numbers and return the result.

```
#import <Foundation/Foundation.h>
```

```
@interface SampleClass:NSObject
- (NSNum *)multiplyA: (NSNum *)a withB: (NSNum *)b;
@end
```

```
@implementation SampleClass
- (NSNum *)multiplyA: (NSNum *)a withB: (NSNum *)b {
    float numb1 = [a floatValue];
    float numb2 = [b floatValue];
    float product = numb1 * numb2;
    NSNum *result = [NSNum numbWithFloat:product];
    return result;
}
@end
```

```
int main() {
```