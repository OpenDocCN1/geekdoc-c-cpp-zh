name compatible with the specified language) and, if your library source is in C++, at the definition site (to instruct the library code to generate a name compatible with the specified language).

The syntax of extern "language" is as follows:

```
extern "language" declaration1();
extern "language" declaration2();
```

Or:

```
extern "language" {
    declaration1();
    declaration2();
}
```

The C++ standard says that any language specification can be used, so in principle the following could be supported by a compiler:

```
extern "C" MyFunc(int i);
extern "FORTRAN" MatrixInvert(Matrix* M);
extern "Pascal" SomeLegacySubroutine(int n);
extern "Ada" AimMissileDefense(double angle);
```

In practice, many compilers only support "C". Each compiler vendor will inform you which language designators they support.

For example, in the following code, the function prototype for docFunction() is specified as an external C function:

```
extern "C" {
    void docFunction(int i);
}
int main()
{
    docFunction(8); // Call the C function.
    return 0;
}
```

The actual definition for docFunction() is provided in a compiled binary file attached in the link phase. The extern keyword informs the compiler that the linked-in code was compiled in C.

A more common pattern for using extern is at the header level. For example, if you are using a graphics library written in C, it probably came with a .h file for you to use. You can write another header file that wraps the original one in an extern block to specify that the entire header defines functions written in C. The wrapper .h file is often named with .hpp to distinguish it from the C version of the header:

```
// graphicslib.hpp
extern "C" {
    #include "graphicslib.h"
}
```