```
for (int i = 0; i < data.Length; i++)
{
    data[i] *= 2; // Modify data in place
}
}
```

// Usage

```
int[] numbers = { 1, 2, 3, 4, 5 };

Span<int> span = numbers.AsSpan();

ProcessData(span);

// Now 'numbers' array is { 2, 4, 6, 8, 10 }

...
```

In this example, `ProcessData` takes a `Span<int>` parameter and modifies the elements in place without creating additional memory allocations or copies. It enables efficient data processing with minimal overhead.