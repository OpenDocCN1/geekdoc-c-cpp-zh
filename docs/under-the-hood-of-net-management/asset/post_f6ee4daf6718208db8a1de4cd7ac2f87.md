
## GC Handles

.NET uses a structure called GCHandle to keep track of heap objects, which can also be used to pass object references between managed and unmanaged domains. .NET maintains a table of GCHandles to achieve this. A GCHandle can be one of four types:

- Normal – tracks standard heap objects
- Weak – used to track short weak references
- Weak Track Resurrection – used for long weak references
- Pinned – used to fix an object at a specific address in memory.

## Object pinning

We can create GC Handles directly in code, and so can use them to create pinned references to objects we need to pass to unmanaged code. Listing 3.11 illustrates the use of creating a pinned handle to an object, which can then be passed to an unmanaged call.

```
byte[] buffer = new byte[512];
GCHandle h = GCHandle.Alloc(buffer, GCHandleType.Pinned);
IntPtr ptr = h.AddrOfPinnedObject();
// Call native API and pass buffer
if (h.IsAllocated) h.Free();
```

**Listing 3.11:** Using GCHandle to pin an object in memory.

Notice how the handle is allocated using Alloc, and then Free is called once the call to the API is complete. Objects will also be pinned if you use a fixed block.

```
unsafe static void Main()
{
    Person p = new Person();
    p.age = 25;
    // Pin p
    fixed (int* a = &p.age)
    {
        // Do something
    } // p unpinned
}
```

Listing 3.12: Pinning using fixed in an unsafe block.

## Problems with object pinning

The main problem with object pinning is that it can cause SOH fragmentation. If an object is pinned during a GC then, by definition, it can't be relocated. Depending on how you use pinning, it can reduce the efficiency of compaction, leaving gaps in the heap.

The best advice is to pin for a very short time and then release, to minimize compaction issues.

## Summary

The good news is that you've made it this far, and that means you've covered a lot of fine detail about .NET memory management. We've actually got to the point where we are touching on the VMM itself, and later on in the book we will go even deeper.

In the meantime, if you want to take a deeper (but by no means definitive) look at how garbage collection works, I recommend you read through Vineet Gupta's notes on the subject. You can find them at HTTP://WWW.VINEETGUPTA.COM/2007/01/NOTES-ON-THE-CLR-GARBAGE-COLLECTOR/.

Now that you are armed with a much deeper knowledge of memory management, the next chapter will take you through the more common pitfalls and actual problems that can occur in .NET applications. Thanks to your "under the hood" knowledge, you should have a better understanding of why these problems occur, which will naturally help you when trying to fix them.

## Section 2: Troubleshooting

### What's Coming Next

In this next section of the book, we’ll go on a tour of .NET and the CLR from a memory perspective. We will look at some common programming structures and idioms, and how memory comes into play as we delve into the background on some common performance issues. Chapter 4 will cover general issues and details of the .NET Framework, and in Chapter 5 we’ll focus on topics specific to certain application-types, or the particular components of an application.

Clearly, there’s a huge amount of ground to be covered, and while these chapters address issues that you may encounter, always bear in mind that every application is different. Although we will present general examples, individual solutions may be unique to specific application architectures. Clearly, we simply cannot cover every possible solution, but developers and architects should be able to utilize the information presented in the next few chapters to identify and fix issues in their own applications and infrastructures.

### Language

The examples presented are written in C# 4 (unless explicitly stated to be otherwise), but the information covered is true of many languages that conform to the common language specification (CLS) – the information provided here applies equally well to VB.NET. Other languages based on the .NET framework may present their own unique challenges, but they are outside of the scope for this book. Languages such as F# or Boo extend the type system, and support language features beyond the traditional .NET languages. These features are provided by the compiler as, ultimately, all .NET code is limited to the same CIL instruction set after compilation.

Of course, some languages may address some of the issues you’re likely to encounter when working with C# or VB.NET more efficiently. Fascinating as this topic undoubtedly is, it’s also beyond the scope of this book, and is constantly evolving, due to the growing number of available hobby languages.

### Best practices

You could spend almost unlimited amounts of time optimizing your code for better performance or memory consumption if you had nothing else to think about. However, other concerns, such as maintainability, security and productivity, *must* be considered. Often the best practice for one goal is not as applicable for another; indeed, in many cases, the opposite is true. The question that you clearly need to consider is “What is the most efficient method for optimizing my code, taking these competing goals into account?” The list below outlines some sensible steps that should be taken to ensure well-behaved code in most common situations, and at minimal cost to other concerns. You may not be familiar with some of these terms or concepts now, but you will be, by the end of this section.

- Use the `IDisposable` interface with the Disposable pattern to release unmanaged resources, and suppress finalization in the Dispose method if no other finalization is required.
- Use the `using` statement to define the scope of a disposable object, unless doing so could cause an exception.
- Use `StringBuilder` when the number of string concatenations is unknown or contained within a loop.
- Initialize the capacity of a `StringBuilder` to a reasonable value, if possible.
- Use **lazy initialization** to defer the cost of instantiating members of a class if the members are not needed when the object is created.
- Use a `struct` to represent any immutable, single value whose instance size is 16 bytes or smaller and which will be infrequently boxed.
- Override the `GetHashCode` and `Equals` methods of a `struct`.
- Mark all fields in a `struct` as `readonly`.
- Use the `readonly` keyword on class fields that should be immutable.
- Implement `INotifyPropertyChanged` on component classes that may be used by binding clients.
- Avoid maintaining `large object graphs` in memory.
- Avoid using `unsigned number types` (except for byte).
- Prefer `CLS-compliant` types.
- Be aware of `variable capture` when using anonymous functions.
- Do not pass delegates to `IQueryable` extension methods.
- Avoid excessive grouping or aggregate functions in LINQ queries.
- Use `static methods` when it is unnecessary to access or mutate state.
- Initialize collections (such as `List<T>`) with the target size, if it is known.
- Consider using content instead of embedded resources for larger artifacts.
- In an IIS hosted application, set the `//compilation/system.web/compilation/debug` attribute to `false` before releasing to production.
- Remove event handlers before disposing of an object.

## Symptom flowcharts

The following flowcharts may help guide you to relevant sections, based on the specific issues you are seeing, which will help to apply the information we're about to cover in the next few chapters.

![](img/fe9ef75d4dfc75d35bdec04f02c8b862_83_0.png)

OutOfMemoryException

Does there appear to be enough memory?

Is this an ASP.NET application?

Chapter 5: IIS and ASP.NET

Chapter 4: Fragmentation

Memory increase over lifespan of application

Properly disposing IDisposable objects?

Is this a WPF or Silverlight application?

Chapter 5: Windows Presentation Foundation

Unfortunately, other application types are beyond the scope of this book. MSDN is an excellent resource, and if you're having trouble with a SharePoint application, this is a great place to start: http://msdn.microsoft.com/SharePointMemory

Large Object Graph?

Chapter 4: Excessive References

Chapter 4: Memory Leaks
