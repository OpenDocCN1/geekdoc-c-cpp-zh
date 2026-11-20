is only accessible within its parent assembly. Classes, interfaces, and enum classes are private by default and, therefore, only visible within their parent assembly. To specify a class as public, you just use the public keyword, like this:

```
public interface class IContainer
{
    // Details of the interface...
};
```

The IContainer interface here is visible in an external assembly because you have defined it as public. If you omit the public keyword, the interface would be private by default and only usable within its parent assembly. You can specify a class, enum, or interface explicitly as private if you want, but it is not necessary.

# Access Specifiers for Class and Interface Members

C++/CLI adds three more access specifiers for class members: internal, public protected, and private protected. The effects of these are described in the comments in the class definition:

```
public ref class MyClass    // Class visible outside assembly
{
public:
    // Members accessible from classes inside and outside the parent assembly

internal:
    // Members accessible from classes inside the parent assembly

public protected:
    // Members accessible in types derived from MyClass outside the parent assembly
    // and in any classes inside the parent assembly

private protected:
    // Members accessible in types derived from MyClass inside the parent assembly
};
```

Obviously, the class must be public for the member access specifiers to allow access from outside the parent assembly. Where the access specifier involves two keywords, such as private protected, the less restrictive keyword inside the assembly and the more restrictive keyword applies outside the assembly. You can reverse the sequence of the keyword pairs, so protected private has the same meaning as private protected.

To use some of these, you need to create an application that consists of more than one assembly, so let's recreate Ex9_15 as a class library assembly plus an application assembly that uses the class library.

# TRY IT OUT Creating a Class Library

To create a class library, you can first create a CLR project with the name Ex9_16lib using the Class Library template. The project contains a header file, Ex9_16lib.h, with the following content: