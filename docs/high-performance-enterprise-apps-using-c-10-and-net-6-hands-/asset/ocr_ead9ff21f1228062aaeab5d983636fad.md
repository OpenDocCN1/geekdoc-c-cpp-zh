```
{
    if ((arrSource == null) || (arrTarget == null))
    {
        throw new System.ArgumentException();
    }
    if ((arrSourceOffset < 0) || (arrTargetOffset < 0) ||
        (intCount < 0))
    {
        throw new System.ArgumentException();
    }
    if ((arrSource.Length - arrSourceOffset < intCount) ||
        (arrTarget.Length - arrTargetOffset < intCount))
    {
        throw new System.ArgumentException();
    }
    fixed (byte* bSource = arrSource, bTarget = arrTarget)
    {
        for (int i = 0; i < count; i++)
        {
            bTarget[arrTargetOffset + i] = bSource[arrSourceOffset +
                i];
        }
    }
}
```

The previous example makes use of the unsafe keyword that enables the use of pointers in the Copy method. Declaring pointers to the source and destination arrays is done through the fixed statement.

# Static delegates

Normal C# delegates contain function pointers and links to chained delegates. A delegate structure is heap-allocated as with reference types with the same memory pressure. When a delegate is used with unmanaged code, it has to be Marshalled.

Now, a static delegate does not have such a complex structure as a normal delegate does. Static delegates are implemented as structs containing only one field, which is a function pointer of type `IntPtr`. This ensures that it