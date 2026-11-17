```
```csharp
{
    private Queue<T> pool = new Queue<T>();

    public T GetObject()

    {
        if (pool.Count > 0)

        {
            return pool.Dequeue();

        }

        else

        {
            return new T(); // Create new object if pool is empty

        }

    }
```
```