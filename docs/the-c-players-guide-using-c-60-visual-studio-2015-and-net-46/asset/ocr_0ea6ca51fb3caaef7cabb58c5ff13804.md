```
public void DoSomethingUnsafe()
{
    unsafe
    {
        // You can now do unsafe stuff here.
    }
}
```

Alternatively, if an entire method is going to be unsafe, you can simply add the **unsafe** keyword to the method declaration:

```
public unsafe void DoSomethingUnsafe()
{
}
```

The name “unsafe” is not the best name. Unsafe code doesn’t mean the code is dangerous, necessarily, it just means that the code is *unverifiable*—the compiler can’t guarantee safety.

In an unsafe context (and only in an unsafe context) you can also create *pointer types*, in addition to value and reference types. Pointer types are a little like reference types, except that they store the actual address of the variable. They aren’t managed references. You can create a pointer to any of the numeric types, **bool**, enumerations, any pointer types (pointers to pointers) and any structs that you’ve made, as long as they don’t contain references. Pointer types are not managed, and they are not garbage collected. They exist almost solely for interoperability with code that is running outside of the .NET Framework. You declare a pointer type with a * by the type:

```
int* p; // A pointer to an integer.
```

There’s actually quite a bit more involved with pointer types than just this, and if you’re going to use them, you’ll need to do some additional learning. I bring them up only so that you know they exist. In reality, it will be pretty rare to need or even want unsafe code and pointer types, it is worth knowing it’s an option. This brings us to the final version of our C# type hierarchy chart:

![](bbox=[0.18, 0.59, 0.83, 0.96])