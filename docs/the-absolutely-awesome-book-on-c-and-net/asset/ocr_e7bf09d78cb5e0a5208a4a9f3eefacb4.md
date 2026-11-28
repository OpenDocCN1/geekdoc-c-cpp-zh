The feature is not restricted to structs. It will also work with reference types but is most beneficial when used with structs as it can avoid unnecessary copying of values.

To further help the compiler with code optimization, another new feature can be used: read-only structs. They will only compile if they are immutable:

```
readonly struct ReadonlyStruct
{
    public int ImmutableProperty { get; }
    //public int MutableProperty { get; set; } // will not compile
}
```

When used as read-only parameters by reference, the compiler doesn't need to create defensive copies for invoking the methods of these structs, as it knows that they cannot modify the struct.

Read-only return values by reference are somewhat similar to read-only parameters by reference:

```
struct Vector3
{
    // other struct members omitted for brevity

    private static readonly Vector3 zero = new Vector3(0, 0, 0);
    public static ref readonly Vector3 Zero => ref zero;
}
```

They return a reference to the caller instead of a copy and the compiler doesn't allow it to be modified if it is assigned to a variable which is also declared as ref readonly. When the value is assigned to a variable that's not ref readonly, it will be copied, and this restriction will be removed:

```
ref readonly var zero = ref Vector3.Zero;
// zero.X = 1; // will not compile
var copy = zero;
copy.X = 1;
```

The final new feature support for structs which must be allocated on the stack, i.e. ref struct types. This imposes several restrictions on how they can be used: