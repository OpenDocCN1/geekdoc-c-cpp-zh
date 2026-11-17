4. Rich Output: Generates detailed reports, including histograms, statistical summaries, and comparison tables.

# Example Usage of BenchmarkDotNet:

```
```csharp
using BenchmarkDotNet.Attributes;
using BenchmarkDotNet.Running;

public class MyBenchmark
{
    private const int N = 1000;
    private readonly int[] data;

    public MyBenchmark()
    {
        data = new int[N];
        // Initialize data array
```