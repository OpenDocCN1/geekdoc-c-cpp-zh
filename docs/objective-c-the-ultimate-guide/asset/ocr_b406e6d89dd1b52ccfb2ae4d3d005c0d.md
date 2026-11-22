# PROPERTIES

Variable properties are used to allow an external class to access the class.
As an example,

```
@property(nonatomic, strong) NSString *myString;
```

# Properties of Accessing

To access properties, use the dot operator. We will do the following to
access the property, as mentioned earlier.

```
self.myString = @"Test";
```

We may also use the set approach, as seen below.

```
[self setMyString:@"Test"];
```

# CATEGORIES

Categories are used to extend existing classes with new methods. We may
add methods to classes that don't even have implementation files where
the real class is defined. The following is an example category for our class:

```
@interface MyExample(customAdditions)
- (void)sampleCategoryMethod;
@end
```

```
@implementation MyExample(categoryAdditions)
- (void)sampleCategoryMethod {
    NSLog(@"Just test category");
}
```

# Arrays

The array classes used in Objective-C are NSMutableArray and NSArray.
The name implies that the former is mutable, whereas the latter is immu-
table. An example is shown below.

```
NSMutableArray *bMutableArray = [[NSMutableArray
alloc] init];
[anArray addObject:@"firstObject"];
NSArray *bImmutableArray = [NSArray alloc]
initWithObjects:@"firstObject",nil];
```