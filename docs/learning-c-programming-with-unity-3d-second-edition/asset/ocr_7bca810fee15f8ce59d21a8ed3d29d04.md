When declaring the new attribute class, we've got several options we can apply.

```
[AttributeUsage(AttributeTargets.Method |
 AttributeTargets.Event |
 AttributeTargets.Delegate,
 AllowMultiple = true,
 Inherited = true)]
```

Additional AttributeTargets can be added using the bitwise operator | to add multiple flags. Such flags were covered in Section 8.9.

```
[Flags]
public enum AttributeTargets
{
    Assembly = 1,
    Module = 2,
    Class = 4,
    Struct = 8,
    Enum = 16,
    Constructor = 32,
    Method = 64,
    Property = 128,
    Field = 256,
    Event = 512,
    Interface = 1024,
    Parameter = 2048,
    Delegate = 4096,
    ReturnValue = 8192,
    GenericParameter = 16384,
    All = 32767
}
```

This changes the option to include both functions and variables. As we've just seen the bitwise operator | in Section 8.9.3, we know that the AttributeTargets enum is set up for bitwise checks.

# 8.10.7 What We've Learned

With a custom attribute, we can simplify with many tasks. An Update attribute with a time delay [UpdateAttribute (3.0f)] helps functions update at their own pace. Not all functions need to be updated at the beginning of each frame.

Each monster could have a different parts of their behavior update at different time values. Smarter, faster monsters can update more often than slower, dumber monsters that have long delays between updates.

If you revive a character, various stats may need to be reset to their default values. If each different character had a different set of stats, the bookkeeping might get more difficult. A [DefaultAttribute(int restoredAmount)] attribute would make the bookkeeping automatic. Just get all the fields that need to be restored and restore them to the indicated restored amount.

Custom attributes provides an easy readable system to attach important information to a function or variable.