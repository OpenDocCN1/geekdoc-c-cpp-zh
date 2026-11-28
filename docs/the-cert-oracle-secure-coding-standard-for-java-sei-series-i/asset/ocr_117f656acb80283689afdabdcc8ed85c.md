This class fails to prevent malicious subclasses but does protect the data in SensitiveClass. Its methods are protected by being declared final. For more information on handling malicious subclasses, see rule OBJ04-J.

# Risk Assessment

Failure to make sensitive classes noncopyable can permit violations of class invariants and provide malicious subclasses with the opportunity to exploit the code to create new instances of objects, even in the presence of the default security manager (in the absence of custom security checks).

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| OBJ07-J | medium | probable | medium | P8 | L2 |

# Bibliography

+   - [McGraw 1998] Twelve rules for developing more secure Java code
+   - [MITRE 2009] CWE-498. Cloneable class containing sensitive information; CWE-491. Public cloneable() method without final (aka “object hijack”)
+   - [Wheeler 2003] 10.6. Java

# OBJ08-J. Do not expose private members of an outer class from within a nested class

A nested class is any class whose declaration occurs within the body of another class or interface. [JLS 2005]. The use of a nested class is error prone unless the semantics are well understood. A common notion is that only the nested class may access the contents of the outer class. Not only does the nested class have access to the private fields of the outer class, the same fields can be accessed by any other class within the package when the nested class is declared public or if it contains public methods or constructors. As a result, the nested class must not expose the private members of the outer class to external classes or packages.

> According to the Java Language Specification, §8.3, “Field Declarations” [JLS 2005]:

Note that a private field of a superclass might be accessible to a subclass (for example, if both classes are members of the same class). Nevertheless, a private field is never inherited by a subclass.

# Noncompliant Code Example

This noncompliant code example exposes the private (x, y) coordinates through the getPoint() method of the inner class. Consequently, the AnotherClass class that belongs to the same package can also access the coordinates.