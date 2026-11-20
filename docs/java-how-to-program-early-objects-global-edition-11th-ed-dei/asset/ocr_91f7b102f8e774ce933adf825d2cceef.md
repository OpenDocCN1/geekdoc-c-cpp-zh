# Section 21.4 Linked Lists

+   - A linked list is accessed via a reference to the first node of the list. Each subsequent node is accessed via the link-reference member stored in the previous node.
+   - By convention, the link reference in the last node of a list is set to null to mark the end of the list.
+   - A node can contain data of any type, including objects of other classes.
+   - A linked list is appropriate when the number of data elements to be stored is unpredictable. Linked lists are dynamic, so the length of a list can increase or decrease as necessary.
+   - The size of a “conventional” Java array cannot be altered—it’s fixed at creation time.
+   - List nodes normally are not stored in contiguous memory. Rather, they’re logically contiguous.
+   - Packages help manage program components and facilitate software reuse.
+   - Packages provide for unique type names that helps prevent naming conflicts (p. 911).
+   - Before a type can be imported into multiple programs, it must be placed in a package. There can be only one package declaration (p. 911) in each Java source-code file, and it must precede all other declarations and statements in the file.
+   - Every package name should start with your Internet domain name in reverse order. After the domain name is reversed, you can choose any other names you want for your package.
+   - When compiling types in a package, the javac command-line option -d (p. 912) specifies where to store the package and causes the compiler to create the package’s directories if they do not exist.
+   - The package name is part of the fully qualified type name (p. 912).
+   - A single-type-import declaration (p. 913) specifies one class to import. A type-import-on-demand declaration (p. 913) imports only the classes that the program uses from a particular package.
+   - The compiler uses a class loader (p. 913) to locate the classes it needs in the classpath. The classpath consists of a list of directories or archive files, each separated by a directory separator (p. 913).
+   - The classpath for the compiler and JVM can be specified by providing the -classpath or -cp option (p. 914) to the java or java command, or by setting the CLASSPATH environment variable. If classes must be loaded from the current directory, include a dot (.) in the classpath.

# Section 21.5 Stacks

+   - A stack is a last-in, first-out (LIFO) data structure (p. 915). The primary methods used to manipulate a stack are push (p. 915) and pop (p. 915), which add a new node to the stack’s top and remove a node from the top, respectively. Method pop returns the removed node’s data.
+   - When a method call is made, the called method must know how to return to its caller, so the return address is pushed onto the program-execution stack. If a series of method calls occurs, the successive return values are pushed onto the stack in last-in, first-out order.
+   - The program-execution stack also contains the memory for the method’s local variables on each method invocation. When the method returns to its caller, the space for that method’s local variables is popped off the stack, and those variables are no longer available to the program.
+   - Stacks are used by compilers to evaluate arithmetic expressions and generate machine-language code to process the expressions.
+   - The technique of implementing each stack method as a call to a List method is called delegation—the stack method invoked delegates (p. 916) the call to the appropriate List method.