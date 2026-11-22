![](bbox=[0.253, 0.113, 0.746, 0.363])

Figure 17: Ordered arrays vs. unordered sets

Data structures reflect the underlying relationships between their elements. The array interpretation of the previous figure could be something like, “Dave is in charge, then Heywood, then Frank, and finally HAL,” whereas the set interpretation is more generic: “Dave, Heywood, Frank, and HAL are part of the crew.”

Other than ordering, sets and arrays have very similar functions and APIs. Some of the most important methods are:

+   - `+(id)setWithObjects:(id)firstObject, ...` – Create a new set by passing a list of objects.
+   - `+(id)setWithArray:(NSArray *)anArray` – Create a new set with the contents of an array. This is a simple way to remove duplicate items from an `NSArray`.
+   - `-(NSUInteger)count` – Return the number of members in the set.
+   - `-(BOOL)containsObject:(id)anObject` – Return YES if the specified object is a member of the set, NO otherwise. `NSArray` does have an identical method, but the `NSSet` version is more efficient.
+   - `-(NSArray *)allObjects` – Return an `NSArray` containing all of the set’s members.

You can iterate through the members of a set using Objective-C’s fast-enumeration syntax, as demonstrated in the following sample. Note that since `NSSet` is unordered, there is no guarantee as to how the objects will appear during the iteration:

```
NSSet *crew = [NSSet setWithObjects:@"Dave", @"Heywood", @"Frank", @"HAL", nil];
for (id member in crew) {
    NSLog(@"%@", member);
}
```