
```csharp
(*p)++;
}
```

Doing this will pin p in place for the duration of the fixed block.

A few minor points to mention with fixed statements:

- You must declare the pointer variable in the fixed statement. You can't use a pre-existing one.
- You can declare multiple pointer variables of the same type in a single fixed statement by separating them by commas.
- You can nest multiple fixed statements inside each other.
- Pointer variables created in a fixed block can't be modified to point to something else.
- After the fixed block, the pointer variable (p in the above code) is out of scope and can't be used.

## Fixed Size Arrays

In C#, an array variable can reference arrays of different lengths during its lifetime:

```csharp
int[] numbers = new int[10];
numbers = new int[1000];
```

In some languages like C and C++, this isn't possible; the array length is baked into the variable's type. If you are interoperating with code that expects fixed size arrays, the mismatch is a problem.

Fortunately, C# does allow you to declare arrays that are fixed size, to facilitate working with code that requires it. You can only declare them in a struct, but this limitation is not very limiting, as this is the exact scenario where you would want them anyway.

To shed a little more light on why you would even want fixed size arrays, consider the following struct:

```csharp
public struct S
{
    public int Value1;
    public int Value2;
    public int[] MoreValues;
}
```

How many bytes will this struct be? If we try to pass this to native, unmanaged code, what would be sent?

This struct would be 12 bytes in size: 4 bytes for Value1, 4 bytes for Value2, and 4 bytes for the reference that is contained in MoreValues. The array data is not contained in a struct instance. A reference to the data is instead. (It is a reference type, after all.)

When you call native code that stores array data in place, normal C# arrays won't be compatible.

But C# allows you to declare fixed size arrays (sometimes called fixed size buffers) to facilitate working with native code that requires it. The following code sample illustrates making a fixed size array:

```csharp
public unsafe struct S
{
    public int Value1;
    public int Value2;
    public fixed int MoreValues[10];
}
```

To make an array a fixed size array, you put the fixed keyword before the type. The size of the array goes at the end of the variable name inside of square brackets, and note that the type is int instead of int[].

With this declaration, the struct itself will contain the data for the array, rather than a reference to data that lives elsewhere. This means that the size of this version of `S` will now be 48 bytes instead of 12: 4 for `Value1`, 4 for `Value2`, and then 4 * 10 = 40 for `MoreValues`.

A struct must be marked with the `unsafe` keyword in order to use fixed size arrays in it.

It is important to point out that the runtime does not perform any sort of index bounds checking on these. If you created an instance of `S`, you could access `MoreValues[33]` and access some other arbitrary memory location beyond the array, which is a dangerous toy to be playing with. (Which is why it can only appear in an `unsafe` context).

## Calling Native Code with Platform Invocation Services

Platform Invocation Services, or `P/Invoke` for short, allows your managed C# code to call native code directly. This is powerful because there is a lot of native code out there that you can utilize, including native C or C++ libraries, operating system calls, or your own C++ code.

The managed C# world and the unmanaged world are quite different from each other. Conversions between managed references and unmanaged pointers and the nuances of marshalling the data across this boundary, means `P/Invoke` can get complicated.

A simple example is in order here. Let's assume that you have some C++ code that defines an `add` method to add two integers together. In your C++ code, you would make sure this method is exported from your DLL (a C++ topic for a different book). In your C# code, you would then be able to import this `add` method using the `DllImport` attribute and the `extern` keyword:

```csharp
public static class DllWrapper
{
    [DllImport("MyDll.dll", EntryPoint="add")]
    static extern int Add(int a, int b);
}
```

When you use the `extern` keyword, you do not provide a body for the method. That is because the actual code for it is defined externally, in your native code library.

Additionally, all `extern` methods must also be `static`.

The `DllImport` attribute tells the compiler that it needs to transform calls to this method into a `P/Invoke` call. This attribute specifies the information needed to perform the correct `P/Invoke` call. At a minimum, the name of the DLL (`MyDll.dll`) must be included. The `EntryPoint` (function name) must also be included if the two don't share the exact same name. `DllImport` has some additional properties not shown here, which can be used to manage the nuances of calling the native code.

With this setup, calls to `DllWrapper.Add(3, 4)` will now jump over to the unmanaged DLL library and invoke the native `add` method, and return with the computed result.

This is a trivial example of calling native code, and real examples can get much more complicated. In particular, getting the signatures right and configuring the `DllImport` attribute properties correctly can be a huge headache. The website `http://www.pinvoke.net` can be very helpful in getting this just right.

## Other Features in C#

### In a Nutshell

- This chapter covers a large collection of random advanced topics. The purpose of this chapter is to ensure that you know they exist.
- yield return produces an enumerator without creating a container like a List.
- const and readonly define compile-time and runtime constants that can't be changed.
- Attributes let you apply metadata to types and their members.
- The nameof operator gets a string representation of a type or member.
- The sizeof operator returns the size of a type.
- The bit shift operators let you play around with individual bits in your data.
- Reflection allows you to inspect code while your program is running.
- IDisposable lets you run custom logic on an object before being garbage collected.
- C# defines a variety of preprocessor directives to give instructions to the compiler.
- Nullable types allow value types to take on a value of null.
- The ?. and ?[] operators let you perform succinct null checks: a?.Property?.Method();
- You can read in command line arguments from the command prompt.
- You can make your own user-defined conversions between types.
- The (dangerous) goto keyword allows you to instantly jump to another location in a method.
- Generic variance governs how a type parameter's inheritance affect the generic type itself.
- Checked contexts will throws exceptions when they overflow. Unchecked contexts do not.

In this chapter, we're going to cruise through a variety of features and tricks that we haven't talked about yet. Some of these are very useful but aren't big enough for their own chapter. Others are less useful, so we'll just cover their basics, and let you explore it in depth if you feel the need.

There is a lot in this chapter and I don't expect you to become a master of it all overnight. Some of these topics are so big that you could write books about it. Many of these topics may not ever apply to you.

There are two real purposes to this chapter. One is to open your eyes to the possibilities with C#. The other is to make it so that when you see these things, instead of being completely blindsided by it, you'll at least be able to say, "Hey, I remember reading something about this!"

You don't necessarily *need* the stuff in this chapter to write C# programs. Everything we've covered up until now will go a very long way. This chapter will help tie together some of the loose ends.

## Iterators and the Yield Keyword

Way back in Chapter 13, we first introduced **foreach** loops. In Chapter 25 we introduced the **IEnumerable<T>** interface, and stated that anything that implements **IEnumerable<T>** can be used in a **foreach** loop. Remember, an **IEnumerable** is simply anything where you can examine multiple values in a container or collection, one at a time. This capability makes types that implement this interface **iterators**.

In addition to a direct **IEnumerable** implementation, you can additionally define an iterator using the **yield** keyword. This would look something like this:

```csharp
class IteratorExample : IEnumerable<int>
{
    public IEnumerator<int> GetEnumerator()
    {
        for (int index = 0; index < 10; index++)
            yield return index;
    }

    IEnumerator IEnumerable.GetEnumerator()
    {
        return GetEnumerator();
    }
}
```

Much of this code should make sense by now. We're simply implementing the **IEnumerable<int>** interface, which requires us to have the **GetEnumerator** method that you see. And since the **IEnumerable<T>** interface is derived from the non-generic **IEnumerable** interface, we also need to define that second method, which just simply calls the first method.

The part that will likely seem strange to you is the **yield return**. As we're iterating, the method will be called multiple times, and each time, it will return the next item that is "yielded". Unlike a normal **return** statement, when we use **yield return**, we're saying, "pause what you're doing here and return this value, but when you come back, start up again here." That is very powerful. For example:

```csharp
public IEnumerator<int> GetEnumerator()
{
    yield return 0;
    yield return 1;
    yield return 4;
    yield return 6;
}
```

Interestingly, the compiler isn't simply turning all yielded values into a list. It is happening one at a time. This means you could theoretically create an iterator that never ends:

```csharp
public IEnumerator<int> GetEnumerator()
{
    int number = 0;
    while(true)
    {
        yield return number;
        number++;
    }
}
```

The calling code could keep calling the iterator forever, or stop when it has completed its job.
