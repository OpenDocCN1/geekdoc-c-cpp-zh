+   * Move is the core memory copy operation in the system, just copying the given number of bytes from a memory location to another (very powerful, very fast, but a tad dangerous)
+   * The ParamCount and the ParamStr functions can be used for processing command line parameters of an application (and do actually work on GUI systems like Windows and Mac as well).
+   * Random and Randomize are two classic functions (likely coming from BASIC) providing you with random values (but truly random only if you remember to call Randomize)
+   * A significant number of core mathematical functions, totally omitted here
+   * Many string processing and string conversion functions (between UTF-16 Unicode, UTF-8, ANSI, and other string formats), some of which are platform specific

> **note** Some of these functions have an indirect definition. In other words, the function is actually a pointer to the real function, so that the original system behavior can be dynamically replaced in code at runtime. (If you know what you are doing, of course, as this can be a good way to trash the entire system.)

# Predefined RTTI Attributes

The last group of data types that I want to mention in this chapter relates to attributes, the extra RTTI information you can attach to any symbol of the language. This topic was covered in Chapter 16, but there I didn't mention the predefined attributes in the system.

Here are the attribute classes defined in the system unit:

+   * TCustomAttribute is the base class defined for all custom attributes. This is the base class you have to inherit attributes from (and it is the only way a class is identified by the compiler as being an attribute, as there is no special declaration syntax).
+   * WeakAttribute is used to indicate weak references under ARC (see Chapter 13)
+   * UnsafeAttribute is also used under ARC for special processing (also covered in Chapter 13)
+   * RefAttribute is apparently used for reference values.
+   * VolatileAttribute indicates volatile variables, which can be modified externally and should not be optimized by the compiler