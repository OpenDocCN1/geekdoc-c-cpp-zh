+   - rev: The revision level's unique identifier.

+   - status: The current state of the content and this property accepts a single enumeration value.

# PROVIDING METADATA TO THE COMPILER WITH ATTRIBUTES

When it comes to features that enable reflection or introspection on types or data, as well as standard procedures for defining language extensions, C++ has been severely lacking. As a result, compilers have created their own extensions specifically for this purpose. The VC++ __declspec() specifier and the GCC __attribute__(...) specifier are two examples. C++11, on the other hand, adds the idea of attributes, which allow compilers to incorporate extensions or even embedded domain-specific languages in a standard fashion. The new C++ standards establish a number of characteristics that all compilers must support.

# How To Do It

Use standard attributes to provide hints for the compiler about various design goals:

+   - To gurantee that the return value from a function cannot be overlooked, declare the function with [[nodiscard]] attribute:

```
[[nodiscard]] int get_value( )
{
    return 30;
}
get value( );
```