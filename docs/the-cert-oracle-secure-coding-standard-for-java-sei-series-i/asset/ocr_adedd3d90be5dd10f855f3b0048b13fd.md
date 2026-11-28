# Bibliography

+   [API 2006]
+   [CVE]
+   [Dowd 2006] Chapter 9, UNIX 1: Privileges and Files
+   [J2SE 2011]
+   [OpenBSD]
+   [Open Group 2004] The open Function and The umask Function
+   [Viega 2003] Section 2.7, Restricting Access Permissions for New Files on UNIX

# FIO02-J. Detect and handle file-related errors

Java's file manipulation methods often indicate failure with a return value instead of throwing an exception. The Java Tutorials for Java 7 [Tutorials 2008] note:

> Prior to the Java SE 7 release, the java.io.File class was the mechanism used for file I/O, but it had several drawbacks.

One of these drawbacks is that:

> Many methods didn't throw exceptions when they failed, so it was impossible to obtain a useful error message. For example, if a file deletion failed, the program would receive a "delete fail" but wouldn't know if it was because the file didn't exist, the user didn't have permissions, or there was some other problem.

Consequently, programs that ignore the return values from file operations often fail to detect those operations have failed. Java programs must check the return values of methods that perform file I/O (this is a specific instance of rule EXP00-J).

# Noncompliant Code Example (delete())

This noncompliant code example attempts to delete a specified file but gives no indication of its success. The Java Platform, Standard Edition 6 API Specification [API 2006] requires File.delete() to throw a SecurityException only when the program lacks authorization to delete the file. No other exceptions are thrown, so the deletion can silently fail.

```
File file = new File(args[0]);
file.delete();
```