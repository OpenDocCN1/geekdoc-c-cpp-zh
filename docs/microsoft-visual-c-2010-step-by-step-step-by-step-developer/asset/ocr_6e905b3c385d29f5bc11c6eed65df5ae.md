calls it after the last reference to an object has disappeared. The syntax for writing a destructor is a tilde (~) followed by the name of the class. For example, here's a simple class that counts the number of existing instances by incrementing a static variable in the constructor and decrementing the same static variable in the destructor:

```
```csharp
class Tally
{
    public Tally()
    {
        this.instanceCount++;
    }

    ~Tally()
    {
        this.instanceCount--;
    }

    public static int InstanceCount()
    {
        return this.instanceCount;
    }

    ...

    private static int instanceCount = 0;
}
```
```

There are some very important restrictions that apply to destructors:

+   - Destructors apply only to reference types. You cannot declare a destructor in a value type, such as a struct.

```
```csharp
struct Tally
{
    ~Tally() { ... } // compile-time error
}
```
```

+   - You cannot specify an access modifier (such as public) for a destructor. You never call the destructor in your own code—part of the runtime called the garbage collector does this for you.

```
```csharp
public ~Tally() { ... } // compile-time error
```
```

+   - A destructor cannot take any parameters. Again, this is because you never call the destructor yourself.

```
```csharp
~Tally(int parameter) { ... } // compile-time error
```
```

Internally, the C# compiler automatically translates a destructor into an override of the Object.Finalize method. The compiler converts the following destructor:

```
```csharp
class Tally
{
    ~Tally() { // your code goes here }
}
```
```