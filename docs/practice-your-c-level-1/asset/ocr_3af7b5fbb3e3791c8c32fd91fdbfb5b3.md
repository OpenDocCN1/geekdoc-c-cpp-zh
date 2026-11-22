+   the following:
+   1. how many bytes are used to represent each string
+   and
+   2. the actual bytes in hexadecimal that represent the string.
+   Note: In C#, when the phrase "Unicode" is mentioned, it is referring to UTF-16 in particular.

```
class Program
{
    public static void PrintBytes(byte[] x)
    {
        if (x.Length == 0) return;
        for (int i = 0; i < x.Length; i++)
        {
            Console.Write("{0:X} ", x[i]);
        }
        Console.WriteLine();
    }

    static void Main(string[] args)
    {
        UnicodeEncoding enc01 = new UnicodeEncoding();
        string s01 = "Hi";
        int byteCount = enc01.GetByteCount(s01);
        Console.WriteLine("Byte count={0}", byteCount);
        byte[] ba01 = enc01.GetBytes(s01);
        PrintBytes(ba01);
        Console.WriteLine();

        string s02 = "He";
        byteCount = enc01.GetByteCount(s02);
        Console.WriteLine("Byte count={0}", byteCount);
        byte[] ba02 = enc01.GetBytes(s02);
        PrintBytes(ba02);
        Console.WriteLine();

        string s03 = "é";
        byteCount = enc01.GetByteCount(s03);
        Console.WriteLine("Byte count={0}", byteCount);
        byte[] ba03 = enc01.GetBytes(s03);
        PrintBytes(ba03);
        Console.ReadKey();
    }
}

Output:
Byte count=2
48 00
Byte count=4
48 00 65 00
Byte count=2
AC 20
```

+   41. Explain why in the answer above, using the variable string01 as an example, the bytes were printed out as 48 00, which is the reverse of the order in which they are supposed to be.

The reason the code outputs 48 00 (i.e. the bytes in the word were printed in reverse order) is because of the little-endian scheme that is employed in both C# and the x86 processor that the code is running on.

As each character was assessed, its bytes were put into the byte array in little-endian order, therefore the lower order value was put into [x] and the higher order value was put into [x+1].

The solution to this is to be cognizant of endianness when accessing/printing out such data.

+   42. Redo the solution to exercise 40, ensuring that the bytes of the input string are output in their proper order (i.e. taking endianness into account).

```
Modify the PrintBytes method as follows:
public static void PrintBytes(byte[] x)
{
    if (x.Length == 0) return;
    if(x.Length % 2==1)
```