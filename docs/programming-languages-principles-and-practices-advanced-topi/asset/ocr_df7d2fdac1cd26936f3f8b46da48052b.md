Note here that the Java import declaration does *not* correspond to the abstract notion of an import in the definition of a module in the previous section. Indeed, an import in the latter sense represents a dependency on external code, and it is more closely related to the C #include statement than to the Java import declaration. Code dependencies in Java are hidden by the fact that the compiler automatically searches for external code using the package name and, typically, a system search path (commonly called CLASSPATH). Package names can also contain extra periods, which are usually interpreted by Java as representing subdirectories. For example, the package myqueue might be best placed in a directory myLibrary, and then the package name would be myLibrary.myqueue. Using the fully qualified name of a library class allows any Java code to access any other public Java code that is locatable along the search path by the compiler, without use of an import declaration. Indeed, the compiler will also check for out-of-date source code files, and recompile all dependent files automatically. Thus, library dependencies can be well hidden in Java. Even the link step in Java does not need any dependency information, since linking is performed only just prior to execution by a utility called the class loader, and the class loader uses the same search mechanism as the compiler to find all dependent code automatically.

# 11.4 Ada Packages

Ada's module mechanism is the package (briefly discussed in Chapter 9), because the package is used in Ada not only to implement modules but also to implement parametric polymorphism.6 An Ada package is divided into a package specification and a package body. A package specification is the public interface to the package, and it corresponds to the syntax or signature of an ADT (Section 11.1). Package specifications and package bodies also represent compilation units in Ada, and can be compiled separately.7 Clients are also compiled separately and linked to compiled package bodies. A package specification in Ada for type Complex is given in Figure 11.10.

```
(1) package ComplexNumbers is

(2) type Complex is private;

(3) function "+"(x,y: in Complex) return Complex;
(4) function "-"(x,y: in Complex) return Complex;
(5) function "*"(x,y: in Complex) return Complex;
(6) function "/"(x,y: in Complex) return Complex;
(7) function "-" (z: in Complex) return Complex;
(8) function makeComplex (x,y: in Float) return Complex;
(9) function realPart (z: in Complex) return Float;
```

Figure 11.10 A package specification for complex numbers in Ada (continues)

6Ada packages should not be confused with Java packages, which are a rather different concept; see the previous section. Some implementations may not require the compilation of a package specification, since the compiled version is essentially a symbol table with the same information as the specification file itself.