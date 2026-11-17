# Questions

+   - Explain what does the CompilerServices.SkipLocalsInitAttribute attribute do?
+   - What does the fixed statement do?
+   - Explain the term function pointer

# Answers

+   1. This flag tells the Common Language Runtime (CLR) to initialize all local variables to 0.
+   2. The fixed statement in C# prevents the garbage collector (GC) from relocating a movable variable in an unsafe context.
+   3. A function pointer is a variable that stores the address of a function that can later be called through it.

# Key terms

+   - Native InterOp
+   - Platform Invoke
+   - Dynamic Linked Libraries
+   - Static Libraries
+   - It Just Works (IJW)
+   - Constant folding
+   - Function pointers

# References

+   - Dynamic Libraries: https://www.techopedia.com/definition/27133/dynamic-library
+   - Static Libraries: https://medium.com/@StueyGK/what-is-c-static-library-fb895b911db1
+   - Marshaling: https://docs.microsoft.com/en-us/dotnet/standard/native-interop/type-marshaling