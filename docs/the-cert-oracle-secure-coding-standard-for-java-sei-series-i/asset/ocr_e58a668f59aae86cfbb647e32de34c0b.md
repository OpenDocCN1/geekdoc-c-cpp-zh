Typically, only one logger is required for the entire program.

# Risk Assessment

Exceptions thrown during data logging can cause loss of data and can conceal security problems.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| ERR02-J | medium | likely | high | P6 | L2 |

**Related Vulnerabilities** HARMONY-5981 describes a vulnerability in the HARMONY implementation of Java. In this implementation, the FileHandler class can receive log messages, but if one thread closes the associated file, a second thread will throw an exception when it tries to log a message.

# Bibliography

+   - [API 2006] Class Logger
+   - [JLS 2005] Chapter 11, Exceptions
+   - [Ware 2008]

# ERR03-J. Restore prior object state on method failure

Objects in general should—and security-critical objects must—be maintained in a consistent state even when exceptional conditions arise. Common techniques for maintaining object consistency include

+   - Input validation (on method arguments, for example)
+   - Reordering logic so that code that can result in the exceptional condition executes before the object is modified
+   - Using rollbacks in the event of failure
+   - Performing required operations on a temporary copy of the object and committing changes to the original object only after their successful completion
+   - Avoiding the need to modify the object at all

# Noncompliant Code Example

This noncompliant code example shows a Dimensions class that contains three internal attributes, the Length, width, and height of a rectangular box. The getVolumePackage()

2. https://issues.apache.org/jira/browse/HARMONY-5981