# Included code sample: SortUsingBlock

```
#import <Foundation/Foundation.h>

int main(int argc, const char * argv[]) {
    @autoreleasepool {
        NSMutableArray *numbers = [NSMutableArray arrayWithObjects:
                                   [NSNumber numberWithFloat:3.0f],
                                   [NSNumber numberWithFloat:5.5f],
                                   [NSNumber numberWithFloat:1.0f],
                                   [NSNumber numberWithFloat:12.2f], nil];

        [numbers
         sortUsingComparator:^NSComparisonResult(id obj1, id obj2) {
             float number1 = [obj1 floatValue];
             float number2 = [obj2 floatValue];
             if (number1 < number2) {
                 return NSOrderedAscending;
             } else if (number1 > number2) {
                 return NSOrderedDescending;
             } else {
                 return NSOrderedSame;
             }
         }];

        for (int i=0; i<[numbers count]; i++) {
            NSLog(@"%i: %0.1f", i, [[numbers objectAtIndex:i] floatValue]);
        }

        return 0;
    }
}
```

Again, this is a straightforward ascending sort, but being able to define the sort algorithm in the same place as the function invocation is more intuitive than having to define an independent function elsewhere in the program. Also notice that you can declare local variables in a block just as you would in a function.

The standard Objective-C frameworks use this design pattern for everything from sorting, to enumeration, to animation. In fact, you could even replace the for-loop in the last example with NSArray's enumeratedObjectsUsingBlock: method, as shown here:

```
[sortedNumbers
 enumerateObjectsUsingBlock:^(id obj, NSUInteger idx, BOOL *stop) {
     NSLog(@"%i: %0.1f", idx, [obj floatValue]);
     if (idx == 2) {
         // Stop enumerating at the end of this iteration.
         *stop = YES;
     }
 }];
```