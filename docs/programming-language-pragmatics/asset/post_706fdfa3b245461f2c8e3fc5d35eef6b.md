
```csharp
using System;
using System.Reflection;

[AttributeUsage(AttributeTargets.Class)]
// Documentation attribute can be applied only to classes
public class DocumentationAttribute : System.Attribute {
    public string author;
    public string date; // these should perhaps be properties
    public double revision;
    public string docString;
    public DocumentationAttribute(string a, string d, double r, string s) {
        author = a; date = d; revision = r; docString = s;
    }
}

[Documentation("Michael Scott",
"July, 2015", 0.1, "Illustrates the use of attributes")]
public class Attr {
    public static void Main(string[] args) {
    System.Reflection.MemberInfo tp = typeof(Attr);
    object[] attrs =
    tp.GetCustomAttributes(typeof(DocumentationAttribute), false);
    // false means doesn't search ancestor classes and interfaces
    DocumentationAttribute a = (DocumentationAttribute) attrs[0];
    Console.WriteLine("author: " + a.author);
    Console.WriteLine("date: " + a.date);
    Console.WriteLine("revision: " + a.revision);
    Console.WriteLine("docString: " + a.docString);
    }
}
```

Figure 16.6 User-defined attributes in C#. This code is roughly equivalent to the Java version in Figure 16.5. AttributeUsage is a predefined attribute indicating properties of the attribute to whose declaration it is attached.

Using an automatic tool to generate SQL queries that implement iterators and other language-level operations.

In an even more ambitious vein, independent tools can be used to modify or analyze programs based on annotations. One could imagine inserting logging code into certain annotated methods, or building a testing harness that called annotated methods with specified arguments and checked for expected results (Exercise 16.11). JML, the Java Modeling Language, allows the programmer to specify preconditions, post-conditions, and invariants for classes, methods, and statements, much like those we considered under “Assertions” in Section 4.1. JML builds on experience with an earlier multilanguage, multi-institution project known as Larch. Like javadoc, JML uses structured comments rather than the newer compiler-supported annotations to express its specifications, so they are not automatically included in class files. A variety of tools can be used, however, to verify that a program conforms to its specifications, either statically (where possible) or at run time (via insertion of semantic checks).

### EXAMPLE 16.30 The Java Modeling Language

### EXAMPLE 16.31 Java annotation processors

Java 5 introduced a program called apt designed to facilitate the construction of annotation processing tools. The functionality of this tool was subsequently integrated into Sun's Java 6 compiler. Its key enabling feature is a set of APIs (in javax.annotation.processing) that allow an annotation processor class to be added to a program in such a way that the compiler will run it at compile time. Using reflection, the class can peruse the static structure of the program (including annotations and full information on generics) in much the same way that traditional reflection mechanisms allow a running program to peruse its own types and structure.

## 16.3.2 Symbolic Debugging

Most programmers are familiar with symbolic debuggers: they are built into most programming language interpreters, virtual machines, and integrated program development environments. They are also available as stand-alone tools, of which the best known is probably GNU's gdb. The adjective symbolic refers to a debugger's understanding of high-level language syntax—the symbols in the original program. Early debuggers understood assembly language only.

In a typical debugging session, the user starts a program under the control of the debugger, or attaches the debugger to an already running program. The debugger then allows the user to perform two main kinds of operations. One kind inspects or modifies program data; the other controls execution: starting, stopping, stepping, and establishing breakpoints and watchpoints. A breakpoint specifies that execution should stop if it reaches a particular location in the source code. A watchpoint specifies that execution should stop if a particular variable is read or written. Both breakpoints and watchpoints can typically be made conditional, so that execution stops only if a particular Boolean predicate evaluates to true.

Both data and control operations depend critically on symbolic information. A symbolic debugger needs to be able both to parse source language expressions and to relate them to symbols in the original program. In gdb, for example, the command print a.b[i] needs to parse the to-be-printed expression; it also needs to recognize that a and i are in scope at the point where the program is currently stopped, and that b is an array-typed field whose index range includes the current value of i. Similarly, the command break 123 if i+j == 3 needs to parse the expression i+j; it also needs to recognize that there is an executable statement at line 123 in the current source file, and that i and j are in scope at that line.

Both data and control operations also depend on the ability to manipulate a program from outside: to stop and start it, and to read and write its data. This control can be implemented in at least three ways. The easiest occurs in interpreters. Since an interpreter has direct access to the program's symbol table and is "in the loop" for the execution of every statement, it is a straightforward matter to move back and forth between the program and the debugger, and to give the latter access to the former's data.

The technology of dynamic binary rewriting (as in Dynamo and Pin) can also be used to implement debugger control [ZRA+08]. This technology is relatively new, however, and is not widely employed in production debugging tools.

For compiled programs, the third implementation of debugger control is by far the most common. It depends on support from the operating system. In Unix, it employs a kernel service known as ptrace. The ptrace kernel call allows a debugger to “grab” (attach to) an existing process or to start a process under its control. The tracing process (the debugger) can intercept any signals sent to the traced process by the operating system and can read and write its registers and memory. If the traced process is currently running, the debugger can stop it by sending it a signal. If it is currently stopped, the debugger can specify the address at which it should resume execution, and can ask the kernel to run it for a single instruction (a process known as single stepping) until it receives another signal.

Perhaps the most mysterious parts of debugging from the user’s perspective are the mechanisms used to implement breakpoints, watchpoints, and single stepping. The default implementation, which works on any modern processor, relies

## DESIGN & IMPLEMENTATION

## 16.6 DWARF

To enable symbolic debugging, the compiler must include symbol table information in each object file, in a format the debugger can understand. The DWARF format, used by many systems (Linux among them), is among the most versatile available [DWA10, Eag12]. Originally developed by Brian Russell of Bell Labs in the late 1980s, DWARF is now maintained by the independent DWARF Committee, led by Michael Eager. Version 5 is expected to appear in late 2015.

Unlike many proprietary formats, DWARF is designed to accommodate a very wide range of (statically typed) programming languages and an equally wide variety of machine architectures. Among other things, it encodes the representation of all program types, the names, types, and scopes of all program objects (in the broad sense of the term), the layout of all stack frames, and the mapping from source files and line numbers to instruction addresses.

Much emphasis has been placed on terse encoding. Program objects are described hierarchically, in a manner reminiscent of an AST. Character string names and once repeated elements are captured exactly once, and then referenced indirectly. Integer constants and references employ a variable-length encoding, so small values take fewer bits. Perhaps most important, stack layouts and source-to-address mappings are encoded not as explicit tables, but as finite automata that generate the tables, line by line. For the tiny gcd program of Example 1.20, a human-readable representation of the DWARF debugging information (as produced by Linux’s readelf tool) would fill more than four full pages of this book. The binary encoding in the object file takes only 571 bytes.
