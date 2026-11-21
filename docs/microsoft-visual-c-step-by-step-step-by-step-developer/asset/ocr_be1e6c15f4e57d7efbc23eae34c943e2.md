| To | Do this |
|---|---|
| Support exception-safe disposal in a class | Implement the IDisposable interface. For example:
```
class SafeResource : IDisposable
{
    public void Dispose()
    {
        // Dispose resources here
    }
}
``` |
| Implement exception-safe disposal for an object that implements the IDisposable interface | Create the object in a using statement. For example:
```
using (SafeResource resource = new SafeResource())
{
    // Use SafeResource here
    ...
}
``` |