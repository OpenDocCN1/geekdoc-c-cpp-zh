ConcurrentModificationException, as a result eliminating the need to lock the collection during iteration. The iterators returned by ConcurrentHashMap are weakly consistent instead of fail-fast. A weakly consistent iterator can tolerate concurrent modification, traverses elements as they existed when the iterator was constructed, and may (but is not guaranteed to) reflect modifications to the collection after the construction of the iterator.

Note that methods such as ConcurrentHashMap.size() and ConcurrentHashMap.isEmpty() are allowed to return an approximate result for performance reasons. Code should avoid relying on these return values when exact results are required.

# Risk Assessment

Failure to ensure the atomicity of two or more operations that must be performed as a single atomic operation can result in race conditions in multithreaded applications.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| VNA03-J | low | probable | medium | P4 | L3 |

# Related Guidelines

+   MITRE CWE
+   CWE-362. Concurrent execution using shared resource with improper synchronization ("race condition")
+   CWE-366. Race condition within a thread
+   CWE-662. Improper synchronization

# Bibliography

+   [API 2006]
+   [Goetz 2006a] Section 4.4.1, Client-side Locking
+   [JavaThreads 2004] Section 5.2.1, ConcurrentHashMap
+   [Lee 2009] Section 8.2, Synchronization and Collection Classes
+   Map & Compound Operation

# VNA04-J. Ensure that calls to chained methods are atomic

Method chaining is a convenient mechanism that allows multiple method invocations on the same object to occur in a single statement. A method-chaining implementation consists of a series of methods that return the this reference. This implementation allows a caller to