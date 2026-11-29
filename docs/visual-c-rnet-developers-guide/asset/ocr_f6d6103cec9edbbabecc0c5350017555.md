```
{
   [default] interface IDoMath;
};
};
```

CLR uses a single technique to describe types. The binary format enables all languages to gain access to type information. Here's the same interface described using managed Visual C++:

```
namespace SOAPAdd
{
   __interface IDoMath
   {
   short DoAdd(short Value1, short Value2);
   };
}
```

**Tip** Don't use the Add | Add Method or Add | Add Property interface context menu entries for a managed Visual C++ component. The IDE produces an invalid entry in the interface code. Hand code the entries using the example in this section.

Anyone who's worked with components in an unmanaged environment knows about IUnknown and the VARIANT type. The first is the root type for all objects, while the second is the root type for all values. Both of these root types are gone under .NET. CLR uses a single root type, System.Object, for all types. Checking against a system- or a user-defined type enables you to detect the type of an incoming value, which is more convenient and error proof than previous techniques.

Given the number of differences between CLR and unmanaged code, MSCORREE must provide some means for translating between the two environments. Every time an application passes a value beyond the MSCORREE boundary, MSCORREE must translate that value in some way. The method used for objects is to create a Runtime Callable Wrapper (RCW) or a COM Callable Wrapper (CCW), depending on the direction of data flow. An RCW acts as a proxy for unmanaged applications, while a CCW acts as a proxy for managed applications. Values are treated differently from objects. MSCORREE can marshal all of the values in the following list directly:

+   - Single
+   - Double
+   - SByte
+   - Byte
+   - Int16
+   - UInt16
+   - Int32
+   - UInt32
+   - Int64
+   - UInt64
+   - Single dimensional arrays containing any of the previous types.

MSCORREE can't marshal some values directly—it must translate them before use. In most cases, this means conversion to a Win32 compatible type. Table 12-2 shows the values that require translation and describes the common method for translating them.