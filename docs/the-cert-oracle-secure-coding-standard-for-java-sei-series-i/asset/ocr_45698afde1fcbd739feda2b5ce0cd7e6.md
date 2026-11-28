# Related Guidelines

The CERT C++ Secure Coding Standard
DCL14-CPP. Avoid assumptions about the initialization order between translation units
ISO/IEC TR 24772:2010
Initialization of variables [LAV]

# Bibliography

+   - [JLS 2005] §8.3.2.1, Initializers for Class Variables
+   - §12.4, Initialization of Classes and Interfaces
+   - [Bloch 2005a] Puzzle 49. Larger than life
+   - [MITRE 2009] CWE-665. Improper initialization

# DCL01-J. Do not reuse public identifiers from the Java Standard Library

Do not reuse the names of publicly visible identifiers, public utility classes, interfaces, or packages in the Java Standard Library.

When a developer uses an identifier that has the same name as a public class, such as Vector, a subsequent maintainer might be unaware that this identifier does not actually refer to java.util.Vector and might unintentionally use the custom Vector rather than the original java.util.Vector class. The custom type Vector can shadow a class name from java.util.Vector, as specified by the JLS, §6.3.2, “Obscured Declarations” [JLS 2005]. This can result in unexpected program behavior.

Well-defined import statements can resolve these issues. However, when reused name definitions are imported from other packages, use of the type-import-on-demand declaration (see the JLS, §7.5.2, “Type-Import-on-Demand Declaration” [JLS 2005]) can complicate a programmer’s attempt to determine which specific definition was intended to be used. Additionally, a common practice that can lead to errors is to produce the import statements after writing the code, often via automatic inclusion of import statements by an IDE. This creates further ambiguity with respect to the names. When a custom type is found earlier than the intended type in the Java include path, no further searches are conducted. Consequently, the wrong type is silently adopted.

# Noncompliant Code Example (Class Name)

This noncompliant code example implements a class that reuses the name of the class java.util.Vector. It attempts to introduce a different condition for the isEmpty() method for