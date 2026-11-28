Vector interface. This would permit client code that intended to use MyVector to remain compatible with code that uses the original implementation of Vector.

# Risk Assessment

Public identifier reuse decreases the readability and maintainability of code.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| DCL01-J | low | unlikely | medium | P2 | L3 |

# Automated Detection

An automated tool can easily detect reuse of the set of names representing public classes or interfaces from the Java Standard Library.

# Related Guidelines

+   - The CERT C Secure Coding Standard PRE04-C. Do not reuse a standard header file name
+   - The CERT C++ Secure Coding Standard PRE04-CPP. Do not reuse a standard header file name

# Bibliography

+   - [JLS 2005] §6.3.2, Obscured Declarations §6.3.1, Shadowing Declarations §7.5.2, Type-Import-on-Demand Declaration §14.4.3, Shadowing of Names by Local Variables
+   - [FindBugs 2008]
+   - [Bloch 2005a] Puzzle 67. All strung out
+   - [Bloch 2008] Item 16. Prefer interfaces to abstract classes

# DCL02-J. Declare all enhanced for statement loop variables final

The enhanced for statement introduced in Java 5 (also known as the for-each idiom) is primarily used for iterating over collections of objects. Unlike the basic for statement, assignments to the loop variable fail to affect the loops iteration order over the underlying set of objects. Consequently, assignments to the loop variable can have an effect other than what is intended by the developer. This provides yet another reason to avoid assigning to the loop variable in a for loop.