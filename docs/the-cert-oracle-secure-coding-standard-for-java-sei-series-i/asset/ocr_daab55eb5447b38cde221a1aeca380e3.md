Interfaces, classes, and class members (such as fields and methods) are access-controlled in Java. The access is indicated by an access modifier (public, protected, or private) or by the absence of an access modifier (the default access, also called package-private access).

Java's type safety means that fields that are declared private or protected or that have default (package) protection should not be globally accessible. However, there are a number of vulnerabilities built in to Java that enable this protection to be overcome such as the misuse of Java reflection. These should come as no surprise to the Java expert because they are well-documented, but they may trap the unwary. For example, a field that is declared public may be directly accessed by any part of a Java program and may be modified from anywhere in a Java program (unless the field is also declared final). Clearly, sensitive information must not be stored in a public field because it could be compromised by anyone who could access the JVM running the program.

Table 1-1 presents a simplified view of the access control rules. An x indicates that the particular access is permitted from within that domain. For example, an x in the “Class” column means that the member is accessible to code present within the same class in which it is declared. Similarly, the “Package” column indicates that the member is accessible from any class (or subclass) defined in the same package, provided that the referring class (or subclass) and the class containing the member were loaded by the same class loader. The same class loader condition applies only to package-private member access.

Classes and class members should be given the minimum possible access so that malicious code has the least opportunity to compromise security. As far as possible, classes should avoid using interfaces to expose methods that contain (or invoke) sensitive code; interfaces should allow only publicly accessible methods, and such methods are part of the public application programming interface (API) of the class. (Note that this is the opposite of Bloch’s recommendation to prefer interfaces for APIs [Bloch 2008, Item 16].) One exception

Table 1-1. Access control rules

| Access Specifier | Class | Package | Subclass | World |
| :--- | :--- | :--- | :--- | :--- |
| Private | x | | | |
| None | x | x | x* | |
| Protected | x | x | x** | |
| Public | x | x | x | x |

*Subclasses within the same package can also access members that have no access specifiers (default or package-private visibility). An additional requirement for access is that the subclasses must be loaded by the class loader that loaded the class containing the package-private members. Subclasses in a different package cannot access such package-private members.
**To reference a protected member, the accessing code must be contained in either the class that defines the protected member or in a subclass of that defining class. Subclass access is permitted without regard to the package location of the subclass.