# Related Guidelines

+   MITRE CWE
+   CWE-667. Improper locking
+   CWE-413. Improper resource locking
+   CWE-366. Race condition within a thread
+   CWE-567. Unsynchronized access to shared data in a multithreaded context

# Bibliography

+   [API 2006] Class AtomicInteger
+   [Bloch 2008] Item 66. Synchronize access to shared mutable data
+   [Goetz 2006a] 2.3, Locking
+   [JLS 2005] Chapter 17, Threads and Locks
+   §17.4.5, Happens-Before Order
+   §17.4.3, Programs and Program Order
+   §17.4.8, Executions and Causality Requirements
+   [Lea 2000a] Section 2.2.7, The Java Memory Model
+   Section 2.1.1.1, Objects and Locks
+   [Tutorials 2008] Java Concurrency Tutorial

# VNA03-J. Do not assume that a group of calls to independently atomic methods is atomic

A consistent locking policy guarantees that multiple threads cannot simultaneously access or modify shared data. When two or more operations must be performed as a single atomic operation, a consistent locking policy must be implemented using either intrinsic synchronization or java.util.concurrent utilities. In the absence of such a policy, the code is susceptible to race conditions.

Given an invariant involving multiple objects, a programmer might incorrectly assume that a group of individually atomic operations is collectively atomic without additional locking. Similarly, programmers might incorrectly assume that use of a thread-safe Collection is sufficient to preserve an invariant that involves the collection's elements without additional synchronization. A thread-safe class can only guarantee atomicity of its individual methods. A grouping of calls to such methods requires additional synchronization.