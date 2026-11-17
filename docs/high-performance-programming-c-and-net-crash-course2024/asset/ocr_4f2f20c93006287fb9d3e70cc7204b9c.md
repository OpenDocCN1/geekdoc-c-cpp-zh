2. Caching and Optimization: The compiled native code is cached in memory to avoid repeated compilation of the same method. The JIT compiler also performs optimizations such as inlining, loop unrolling, and code reordering to improve execution speed.

3. Execution: The optimized native code is executed directly by the CPU, resulting in faster and more efficient execution compared to interpreting IL code.

# Example of JIT Compilation:

```
```csharp
public class Calculator
{
    public int Add(int a, int b)
    {
        return a + b;
    }
}
```
```