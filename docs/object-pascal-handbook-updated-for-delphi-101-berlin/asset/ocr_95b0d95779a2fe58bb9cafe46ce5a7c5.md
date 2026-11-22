few special functions of the runtime library that specifically support generic types; the second (and much more powerful) is to define generic classes with constraints on the types you can use.

I'll focus on the first technique in this section and on constraints in the next section. As I mentioned, there are some RTL functions that work on the parametric type (T) of generic type definition:

+   - Default (T) is actually a new function introduced along with generics that returns the empty or “zero value” or null value for the current type; this can be zero, an empty string, nil, and so on; the zero-initialized memory has the same value of a global variable of the same type (differently from local variables, in fact, global ones are initialized to “zero” by the compiler);
+   - TypeInfo (T) returns the pointer to the runtime information for the current version of the generic type; you’ll find a lot more information about type information in Chapter 16;
+   - SizeOf (T) returns memory size of the type in bytes (which in case of a reference type like a string or an object would be the size of the reference, that is 4 bytes for a 32-bit compiler and 8 bytes for a 64-bit compiler).
+   - IsManagedType (T) indicates if the type is managed in memory, as happens for strings and dynamic arrays
+   - HasWeakRef (T) is tied to ARC-enabled compilers, and indicates whether the target type has weak references, requiring specific memory management support
+   - GetTypeKind (T) is a shortcut for accessing the type kind from the type information; which is a slightly higher level type definition than the one returned by TypeInfo.

> **note** All of these methods return compiler evaluated constants rather than calling actual functions at runtime. The importance of this is not in the fact these operations are very fast, but that this makes it possible for the compiler and the linker to optimize the generated code, removing unused branches. If you have a case or an if statement based on the return value of one of these functions, the compiler can figure out that for a given type only one of the branches is going to be executed, removing the useless code. When the same generic method is compiled for a different type, it might end up using a different branch, but again the compiler can figure out up front and optimize the size of the method.

The GenericTypeFunc application project has a generic class showing the three generic type functions in action:

```
type
TSampleClass<T> = class
  private
  data: T;
```