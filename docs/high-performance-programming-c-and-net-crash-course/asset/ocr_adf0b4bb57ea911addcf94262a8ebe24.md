```
```csharp
{
public void ProfileMemoryUsage()
{
    long initialMemory = GC.GetTotalMemory(true);
    // Allocate memory-intensive objects
    List<int> numbers = new List<int>();
    for (int i = 0; i < 1000000; i++)
    {
        numbers.Add(i);
    }
    long finalMemory = GC.GetTotalMemory(true);
    long memoryUsage = finalMemory - initialMemory;
    Console.WriteLine($"Memory Usage: {memoryUsage} bytes");
}
}
```
```