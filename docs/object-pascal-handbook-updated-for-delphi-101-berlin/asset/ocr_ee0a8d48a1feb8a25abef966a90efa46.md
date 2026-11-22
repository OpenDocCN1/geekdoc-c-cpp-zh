The Int64 type represents integer numbers with up to 18 digits. This type is fully supported by some of the ordinal type routines (such as High and Low), numeric routines (such as Inc and Dec), and string-conversion routines (such as IntToStr) of the run time library.

# Aliased Integral Types

If you have a hard time remembering the difference between a ShortInt and a SmallInt (including which one is effectively smaller), rather than the actual type you can use one of the predefined aliases declared in the System unit:

```
type
Int8 = ShortInt;
Int16 = SmallInt;
Int32 = Integer;
UInt8 = Byte;
UInt16 = Word;
UInt32 = Cardinal;
```

Again, these types don't add anything new, but are probably easier to use, as it is simple to remember the actual implementation of an Int16 rather than that of a SmallInt. These type aliases are also easier to use for developers coming from C and other languages that use similar type names.

# Integer Type, 64 Bit, NativeInt, and LargeInt

In 64-bit versions of Object Pascal you may be surprised to learn that the Integer type is still 32 bit. It is so because this is the most efficient type for numeric processing.

It is the Pointer type (more about pointers later on) and other related reference types that are 64 bit. If you need a numeric type that adapts to the pointer size and the native CPU platform, you can use the two special NativeInt and NativeUInt aliased types. These are 32 bit on 32-bit platform and 64 bit on 64-bit platforms.

A slightly different scenario happens for the LargeInt type, which is often used to map to native platform API functions. This is 32 bit on 32-bit platforms and on Windows 32 bit, while it is 64 bit on 64-bit ARM platform. Better stay away from it unless you need it specifically for native code in a way it adapts to the underlying operating system.

# Integer Types Helpers

While the Integer types are treated separately from objects in the Object Pascal language, it is possible to operate on variables (and constant values) of these types with