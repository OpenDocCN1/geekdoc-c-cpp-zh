```
[StructLayout(LayoutKind.Sequential, Pack = 0)]
public struct Sequential
{
    private byte b;
    private char c;
    private float f;
    private int i;

    public byte Byte
    {
        get { return b; }
        set { b = value; }
    }

    public char Char
    {
        get { return c; }
        set { c = value; }
    }

    public float Float
    {
        get { return f; }
        set { f = value; }
    }

    public int Integer
    {
        get { return i; }
        set { i = value; }
    }
}
```

Listing 4-35: Struct layout with no packing. May slow down memory retrieval.

The LayoutKind.Explicit value gives you full control over your data. However, you should have a good reason for doing this, such as calling unmanaged code that explicitly needs data laid out in a specific manner, as this process is error prone and could lead to data corruption. Listing 4-36 gives an example.