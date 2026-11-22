```
```objective-c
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

# “AUTOMATIC REFERENCE COUNTING” OR ARC

Automatic Reference Counting, or ARC, employs the same reference counting approach as MRR, but it inserts the proper memory management method calls for us to build time. For new projects, we are highly recommended to adopt ARC. If we utilize ARC, we usually don't need to know about the underlying implementation detailed in this chapter, while