# 10 Objective-C

```
```
- (void)sampleMethod;
@end
```
```

```
```
@implementation SampleClass
- (void)sampleMethod {
    NSLog(@"Hello, Everyone \\n");
}
@end
```
```

```
```
int main() {
    /* first program in the Objective-C */
    SampleClass *sampleClass = [[SampleClass alloc]
        init];
    [sampleClass sampleMethod];
    return 0;
}
```
```

Let's examine several components of the code above:

+   - The first line of the code, #import <Foundation/Foundation.h>, is a preprocessor instruction that instructs an Objective-C compiler to import the Foundation.h file before real compilation.
+   - The following line @interface SampleClass:NSObject demonstrates interface creation. It inherits the foundation class for all objects, NSObject.
+   - (void)sampleMethod; demonstrates how to define a method.
+   - The following line, @end, signifies the end of an interface.
+   - The following line demonstrates how to implement the interface SampleClass.
+   - The SampleMethod is implemented in the following line, (void) sampleMethod.
+   - The next line @end signifies the conclusion of an implementation.
+   - The following line, int main(), is the program's main function, where execution starts.