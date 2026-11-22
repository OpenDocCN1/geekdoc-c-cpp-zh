normal (non-pointer) int variable. However, things get much more interesting when you start moving pointers around with the ++ and -- operators. For example, we can increment the pointer to the next memory address as follows:

```
pointer++;
NSLog(@"The next value is: %i", *pointer);
```

Since an array is a contiguous block of memory, the pointer will now rest at the address of the second element of the array. As a result, the NSLog() call should display 32 instead of 15. This can be visualized as the following:

![](bbox=[0.41, 0.3, 0.61, 0.38])

# Figure 16: Incrementing the pointer to the second element of an array

Pointers provide an alternative way to iterate through an array. Instead of accessing items via the square brackets (e.g., someValues[i]), you can simply increment the pointer and dereference it to get the next value:

```
for (int i=0; i<5; +++) {
	pointer++;
	NSLog(@"The value at index %i is: %i", i, *pointer);
}
```

Pointers have innumerable uses in high-performance applications, but in reality, you probably won't need to use pointers with native arrays unless you're building a data-intensive application that is seriously concerned with speed.

However, pointers are still very important to Objective-C programs because every object is referenced through a pointer. This is why all of the data structures in the upcoming Foundation Data Structures section are declared as pointers (e.g., NSNumber *someNumber, not NSNumber someNumber).

# Void

The void type represents the absence of a value. Instead of typing variables, void is used with functions and methods that don't return a value. For example, the sayHello method from the previous chapter didn't return anything, and it was thus defined with the void data type:

```
- (void)sayHello;
```