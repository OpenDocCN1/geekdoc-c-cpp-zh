world of Internet applications, one can even create conventions by which a program can "query" a newly discovered object to see what methods it implements, and then choose which of these to call.

There are dangers, of course, associated with the undisciplined use of reflection. Because it allows an application to peek inside the implementation of a class (e.g., to list its private members), reflection violates the normal rules of abstraction and information hiding. It may be disabled by some security policies (e.g., in sandboxed environments). By limiting the extent to which target code can differ from the source, it may preclude certain forms of code improvement.

EXAMPLE 16.19
What not to do with reflection

Perhaps the most common pitfall of reflection, at least for object-oriented languages, is the temptation to write case (switch) statements driven by type information:

```
procedure rotate(s : shape)
case shape.type of
square: rotate_square(s) --- don't do this in Java!
triangle: rotate_triangle(s)
circle: ... --- no-op
...
```

While this kind of code is common (and appropriate) in Lisp, in an object-oriented language it is much better written with subtype polymorphism:

```
s.rotate() --- virtual method call
```

# Java Reflection

EXAMPLE 16.20
Java class-naming conventions

Java's root class, Object, supports a getClass method that returns an instance of java.lang.Class. Objects of this class in turn support a large number of reflection operations, among them the getName method we used in Example 16.18. A call to getName returns the fully qualified name of the class, as it is embedded in the package hierarchy. For array types, naming conventions are taken from the JVM:

```
int[] A = new int[10];
System.out.println(A.getClass().getName()); // prints "[I"
String[] C = new String[10];
System.out.println(C.getClass().getName()); // "[Ljava.lang.String;"
Foo[] D = new Foo[10][10];
System.out.println(D.getClass().getName()); // "[[LFoo;"
```

Here Foo is assumed to be a user-defined class in the default (outermost) package. A left square bracket indicates an array type; it is followed by the array element type. The built-in types (e.g., int) are represented in this context by single-letter names (e.g., T). User-defined types are indicated by an L, followed by the fully qualified class name and terminated by a semicolon. Notice the similarity of the second example (C) to entry #12 in the constant pool of Figure 16.1: that entry