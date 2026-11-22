```
int main(int argc, const char * argv[]) {
@autoreleasepool {
NSNumber *n1 = [NSNumber numberWithFloat:22.5f];
NSNumber *n2 = [NSNumber numberWithFloat:8.0f];
NSNumber *n3 = [NSNumber numberWithFloat:-2.9f];
NSNumber *n4 = [NSNumber numberWithFloat:13.1f];
NSArray *numbers = [NSArray arrayWithObjects:n1, n2, n3, n4, nil];
NSLog(@"%@", numbers);
NSArray *sortedNumbers = [numbers
sortedArrayUsingFunction:sortFunction
context:NULL];
NSLog(@"%@", sortedNumbers);
}
return 0;
}
```

The second NSLog() output should show the numbers in ascending order from -2.9 to 22.5. sortedNumbers is an entirely new array, and the numbers variable remains unaltered. They do, however, point to the same instances of n1, n2, n3, and n4.

# NSMutableArray

NSMutableArray is the mutable counterpart of NSArray. It's possible to change items after the array has been allocated and to extend or shrink the array by an arbitrary number of elements. While not as efficient as NSArray, the ability to incrementally add or remove items makes NSMutableArray a common data structure in Objective-C applications. NSMutableArray is a subclass of NSArray, so both can be created, accessed, and sorted using the methods in the previous section, but they also provide a few extra methods for manipulating their contents:

+   - +(id)arrayWithCapacity: (NSUInteger)numItems – Create an empty mutable array. The numItems argument is used as a size hint, so it should be roughly the number of initial items you plan to store.
+   - -(void)addObject: (id)anObject – Add the given object to the end of the existing array.
+   - -(void)insertObject: (id)anObject atIndex: (NSUInteger)anIndex – Insert the given object into the specified index.
+   - -(void)removeObjectAtIndex: (NSUInteger)anIndex – Remove the object at the specified index.
+   - -(void)removeAllObjects – Clear the array.
+   - -(void)replaceObjectAtIndex: (NSUInteger)anIndex withObject: (id)anObject – Overwrite the object at anIndex with anObject.