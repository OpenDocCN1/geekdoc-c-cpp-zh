```
```objectivec
#import <Foundation/Foundation.h>

@interface SampleClass:NSObject
- (void)sampleMethod;
@end

@implementation SampleClass
- (void)sampleMethod {
    NSLog(@"Hello, Everyone \\n");
}

- (void)dealloc {
    NSLog(@"Object deallocated");
    [super dealloc];
}

@end

int main() {
    /* my first program in the Objective-C */
    SampleClass *sampleClass = [[SampleClass alloc]
    init];
    [sampleClass sampleMethod];

    NSLog(@"Retain Count after the initial allocation:
    %d",
    [sampleClass retainCount]);
    [sampleClass retain];

    NSLog(@"Retain Count after the retain: %d",
    [sampleClass retainCount]);
    [sampleClass release];
    NSLog(@"Retain Count after the release: %d",
    [sampleClass retainCount]);
    [sampleClass release];
    NSLog(@"SampleClass dealloc will call before
    this");

    // Should set object to nil
    sampleClass = nil;
    return 0;
}
```
```