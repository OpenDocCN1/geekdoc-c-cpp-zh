The extern keyword indicates the body of the method is defined outside of your C# code. You don't supply a body at all, but just end the line with a semicolon. The DllImport attribute (Level 47) indicates the native library and method to use when Add is called. (EntryPoint is not required if the method names are an exact match.)

All extern methods must be static, and you generally do not want to make them public for security reasons.

A call to DllWrapper.Add(3, 4) would send those two int parameters over to the unmanaged library, invoke the native add method, and return the result.

This example is a trivial one; real examples tend to be much more complicated. Even just getting the signatures and configuring the DllImport attribute can be a massive headache. The website http://www.pinvoke.net can help get this right.

| Knowledge Check | Unsafe Code | 25 XP |

Know your knowledge with the following questions:

+   1. True/False. Unsafe code is inherently dangerous.
+   2. What keyword makes something an unsafe context?
+   3. What keyword pins a reference in place?
+   4. How do you denote a type that is a pointer to an int?

Answers: (1) False. (2) unsafe. (3) fixed. (4) int*.