
## Accessing Memory Directly with Pointers

Although I am introducing *pointers* as if they are a new topic, in reality pointers are not new at all. You have been using references *freely* in your code, and a reference is simply a type-safe pointer. You have already seen how variables that represent objects and arrays actually store the memory address of where the corresponding data (the *referent*) is stored. A pointer is simply a variable that stores the address of something else in the same way as a reference. The *difference* is that C# does not allow you direct access to the actual content of the referent. With a reference, the variables are treated syntactically as if it stores the actual content of the referent.

C# references are designed to make the language simpler to use and to prevent you from inadvertently doing something that corrupts the contents of memory. With a pointer, however, the actual memory address is available to you. This gives you a lot of power to perform new kinds of operations. For example, you can add 4 bytes to the address in order to examine or even modify whatever data happens to be stored 4 bytes further in memory.

There are two main reasons for using pointers:

- **Backward compatibility**—Since all the facilities provided by the .NET runtime, it is still possible to call native Windows API functions, and for some operations this may be the only way to accomplish your task. These API functions are generally written in C++ or C# and often require pointers as parameters. However, in many cases it is possible to write the `DllImport` declaration in a way that avoids use of pointers—for example, by using the `System.IntPtr` class.

- **Performance**—On those occasions when speed is of the utmost importance, pointers can provide a route to optimized performance. If you know what you are doing, you can ensure that data is accessed or manipulated in the most efficient way. However, be aware that more often than not, there are other areas of your code where you can likely make the necessary performance improvements without resorting to using pointers. Trying a code profiler to look for the bottlenecks in your code; Visual Studio includes a code profiler.

Low-level memory access has a price. The syntax for using pointers is more complex than that for reference types, and pointers are unquestionably more difficult to use correctly. You need good programming skills and an excellent ability to think carefully and logically about what your code is doing to use pointers successfully. Otherwise, it is very easy to introduce subtle, difficult-to-find bugs into your program when using pointers. For example, it is easy to overwrite other variables, cause stack overflows, access areas of memory that don’t store any variables, or even overwrite information about your code that is needed by the .NET runtime, thereby crashing your program.

Despite these issues, pointers remain a very powerful and flexible tool in the writing of efficient code.

> **WARNING** I strongly advise against using pointers unnecessarily because your code will not only be harder to write and debug, but it will also fail the memory type safety checks imposed by the CLR.

## Writing Unsafe Code with the unsafe Keyword

As a result of the risks associated with pointers, C# allows the use of pointers only in blocks of code that you have specifically marked for this purpose. The keyword to do this is `unsafe`. You can mark an individual method as being `unsafe` like this:

```
unsafe int GetSomeNumber()
{
    // code that can use pointers
}
```

Any method can be marked as unsafe, regardless of what other modifiers have been applied to it (for example, static methods or virtual methods). In the case of methods, the unsafe modifier applies to the method’s parameters, allowing you to use pointers as parameters. You can also mark an entire class or struct as unsafe, which means that all its members are assumed unsafe:

```
unsafe class MyClass
{
    // any method in this class can now use pointers
}
```

Similarly, you can mark a member as unsafe:

```
class MyClass
{
    unsafe int* pX; // declaration of a pointer field in a class
}
```

Or you can mark a block of code within a method as unsafe:

```
void MyMethod()
{
    // code that doesn’t use pointers
    unsafe
    {
        // unsafe code that uses pointers here
    }
    // more ‘safe’ code that doesn’t use pointers
}
```

Note, however, that you cannot mark a local variable by itself as unsafe:

```
int MyMethod()
{
    unsafe int* pX; // WRONG
}
```

If you want to use an unsafe local variable, you need to declare and use it inside a method or block that is unsafe. There is one more step before you can use pointers. The C# compiler rejects unsafe code unless you tell it that your code includes unsafe blocks. You can configure unsafe code by setting the AllowUnsafeBlocks in the .csproj project file as shown, or you can select the Allow Unsafe Code check box in the Visual Studio Build Project Properties settings:

```
<PropertyGroup>
    <AllowUnsafeBlocks>True</AllowUnsafeBlocks>
</PropertyGroup>
```

## Pointer Syntax

After you have marked a block of code as unsafe, you can declare a pointer using the following syntax:

```
int* pWidth, pHeight;
double* pResult;
byte*[] pFlags;
```

This code declares four variables: pWidth and pHeight are pointers to integers, pResult is a pointer to a double, and pFlags is an array of pointers to bytes. It is common practice to use the prefix p in front of names of pointer variables to indicate that they are pointers. When used in a variable declaration, the symbol * indicates that you are declaring a pointer (that is, something that stores the address of a variable of the specified type).

When you have declared variables of pointer types, you can use them in the same way as normal variables, but first you need to learn two more operators:

- & means the address of, and converts a value data type to a pointer—for example, int to *int.

- * means the content of this address, and converts a pointer to a value data type—for example, *float to float. This operator is known as the indirection operator (or the de-reference operator).

You can see from these definitions that & and * have opposite effects.

> NOTE You might be wondering why it is possible to use the symbols & and * in this manner because these symbols also refer to the operators of bitwise AND (&) and multiplication (*). Actually, it is always possible for both you and the compiler to know what is meant in each case because with the pointer meanings, these symbols always appear as unary operators—they act on only one variable and appear in front of that variable in your code. By contrast, bitwise AND and multiplication are binary operators—they require two operands.

The following code shows examples of how to use these operators:

```
int x = 10;
int* px, * py;
px = &x;
py = px;
*py = 20;
```

You start by declaring an integer, x, with the value 10 followed by two pointers to integers, px and py. You then set px to point to x (that is, you set the content of px to the address of x). Then you assign the value of px to py, so that py also points to x. Finally, in the statement *py = 20, you assign the value 20 as the contents of the location pointed to by py—in effect changing x to 20 because py happens to point to x. Note that there is no particular connection between the variables py and x. It is just that at the present time, py happens to point to the memory location at which x is held.

To get a better understanding of what is going on, consider that the integer x is stored at memory locations 0x12F8C4 through 0x12F8C7 (1243332 to 1243335 in decimal) on the stack (there are four locations because an int occupies 4 bytes). Because the stack allocates memory downward, this means that the variable px will be stored at locations 0x12F8C0 to 0x12F8C3, and py will end up at locations 0x12F8BC to 0x12F8BF. Note that px and py also occupy 4 bytes each. That is not because an int occupies 4 bytes, but because on a 32-bit application you need 4 bytes to store an address. With these addresses, after executing the previous code, the stack will look like Figure 17-5.

| Address | Value |
|---|---|
| 0x12F8C4-0x12F8C7 | x=20 (=0x14) |
| 0x12F8C0-0x12F8C3 | px=0x12F8C4 |
| 0x12F8BC-0x12F8BF | py=0x12F8C4 |

FIGURE 17-5
