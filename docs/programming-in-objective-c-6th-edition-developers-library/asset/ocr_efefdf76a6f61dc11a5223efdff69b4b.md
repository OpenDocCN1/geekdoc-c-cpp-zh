affect the reference count of the object.

+   - When your application terminates, all the memory your objects take up is released, regardless of whether they were in the autorelease pool.
+   - When you develop Cocoa or iOS applications, autorelease pools will be created and drained throughout execution of the program. (This will happen each time an event occurs.) In such cases, if you want to ensure that an autoreleased object survives automatic deallocation when the autorelease pool is drained, you need to retain it. All objects that have a reference count greater than the number of autorelease messages they have been sent will survive the release of the pool.

# Automatic Reference Counting

ARC eliminates all the potential pitfalls associated with manual reference counting. Under the hood, reference counts are still being maintained and tracked. However, the system determines when to retain an object and when to autorelease or release it. You don't have to worry about it at all.

And you don't have to worry about returning allocated objects from methods. The compiler figures out how that object's memory needs to be managed by generating the correct code to autorelease or retain the returned object as necessary.

# Strong Variables

By default, all object pointer variables are strong variables. That means that assigning an object reference to such a variable causes that object to be automatically retained. Further, the old object reference will be released before the assignment is made. Finally, strong variables are initialized to zero by default. And that's true whether it's an instance variable or a local or global variable.

Look at this code, which creates and sets two Fraction objects.

Click here to view code image

```
Fraction *f1 = [[Fraction alloc] init];
Fraction *f2 = [[Fraction alloc] init];

[f1 setTo: 1 over: 2];
[f2 setTo: 2 over: 3];
```

Now when you write the following using manual memory management

```
f2 = f1;
```

the effect is to just copy the reference to the Fraction object f1 into f2. The Fraction object referenced by f2 would be lost as a result, as its value is overwritten. This creates what's known as a memory leak (a variable that is no longer referenced and therefore can't be released).

If you're using ARC, f1 and f2 are both strong variables. So, the previous assignment actually works like this:

Click here to view code image

```
[f1 retain]; // retain new value
[f2 release]; // release the old value
f2 = f1; // copy the reference
```

Of course, you don't see this happening because the compiler does all the work for you. You just the