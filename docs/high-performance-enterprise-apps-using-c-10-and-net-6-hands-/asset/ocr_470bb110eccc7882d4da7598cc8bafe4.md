In this chapter, we have looked at how to create a responsive user interface. It will concentrate on threads and background code.

# Points to remember

+   - Generation 0 is the youngest generation and contains short-lived objects such as temporarily variables, which causes garbage collection to happen the most frequently.
+   - Generation 1 also contains short-lived objects, but it acts as a buffer between short-lived objects and long-lived objects.
+   - Generation 2 contains long-lived objects such as static objects or data that lives for the duration of the process.

# Questions

+   1. Explain the term SOH.
+   2. Explain the term LOH.

# Answers

+   1. Small .NET objects (less than 85,000 bytes/85KB) are allocated onto the small object heap (SOH).
+   2. An object that is greater than or equal to 85KB in size is considered a large object and is allocated onto the large object heap.

# Key terms

+   - Common Language Runtime
+   - Garbage Collector
+   - GCSettings.LargeObjectHeapCompactionMode

# References

+   - Common Language Runtime: https://forums.codeguru.com/showthread.php?2369619-NET-