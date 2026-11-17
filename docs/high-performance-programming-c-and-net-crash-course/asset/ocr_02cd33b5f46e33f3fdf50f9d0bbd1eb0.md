```
}
}

[Benchmark]
public void ProcessDataWithSpan()
{
    for (int i = 0; i < N; i++)
    {
        spanData[i] = i * i; // Modify data using Span<T>
    }
}

class Program
{
```