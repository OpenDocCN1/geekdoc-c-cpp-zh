passed with the argument. The Reverse method reverses the content of the span. The IndexOf method returns the index of the span passed with the argument (code file SpanSample/Program.cs):

```
private static void SpanExtensions()
{
    Console.WriteLine(nameof(SpanExtensions));
    Span<int> span1 = new int[] { 1, 5, 5, 11, 71, 22, 19, 21, 33 }.AsSpan();
    Span<int> span2 = span1.Slice(3, 4);
    bool overlaps = span1.Overlaps(span2));
    Console.WriteLine($"{nameof(overlaps)}: {overlaps}");
    span1.Reverse();
    Console.WriteLine($"{nameof(span1)} reversed: {string.Join(", ", span1.ToArray())}");
    Console.WriteLine($"{nameof(span2)} (a slice) after reversing span1: " +
        $"{string.Join(", ", span2.ToArray())}");
    int index = span1.IndexOf(span2);
    Console.WriteLine($"{nameof(index)} of span2 in span1: {index}");
    Console.WriteLine();
}
```

Running the program produces this output:

SpanExtensions
span1 overlaps span2: True
span1 reversed: 33, 21, 19, 22, 71, 11, 5, 5, 1
span2 (a slice) after reversing span1: 22, 71, 11, 5
index of span2 in span1: 3

Other extension methods defined for the Span type are StartsWith to check if a span starts with the sequence of another span, SequenceEqual to compare the sequence of two spans, SequenceCompareTo for ordering of sequences, and LastIndexOf which returns the first matching index starting from the end of the span.

# PLATFORM INVOKE

Not all the features of Windows API calls are available from .NET. This is true not only for old Windows API calls but also for very new features. Maybe you’ve written some DLLs that export unmanaged methods and you would like to use them from C# as well.

To reuse an unmanaged library that doesn’t contain COM objects—it contains only exported functions—you can use Platform Invoke (P/Invoke). With P/Invoke, the CLR loads the DLL that includes the function that should be called and marshals the parameters.

To use the unmanaged function, first you have to determine the name of the function as it is exported. You can do this by using the dumpbin tool with the /exports option.

For example, the command

```
dumpbin /exports c:\windows\system32\kernel32.dll | more
```

lists all exported functions from the DLL kernel32.dll. In the example, you use the CreateHardLink Windows API function to create a hard link to an existing file. With this API call, you can have several filenames that reference the same file as long as the filenames are on one hard disk only. This API call is not available from .NET Core, so you must use platform invoke.

To call a native function, you have to define a C# external method with the same number of arguments, and the argument types that are defined with the unmanaged method must have mapped types with managed code.

The Windows API call CreateHardLink has this definition in C++:

```
BOOL CreateHardLink(
LPCTSTR lpFileName,
```