Our code can use clean, simple syntax without giving up information hiding and abstraction! A property's getter and setter do not need to have the same accessibility level. Either getter or setter can reduce accessibility from what the property has. If we want the property to have a public getter and a private setter, we could do this:

```
`public float Width
{
    get => _width;
    private set => _width = value;
}`
```

# ## AUTO-IMPLEMENTED PROPERTIES

Some properties will have complex logic for its getter, setter, or both. But others do not need anything fancy and end up looking like this:

```
`public class Player
{
    private string _name;

    public string Name
    {
        get => _name;
        set => _name = value;
    }
}`
```

Because these are commonplace, there is a concise way to define properties of this nature called an *auto-implemented property* or an *auto property*:

```
`public class Player
{
    public string Name { get; set; }
}`
```

You don't define bodies for either getter or setter, and you don't even define the backing field. You just end the getter and setter with a semicolon. The compiler will generate a backing field for this property and create a basic getter and setter method around it.

The backing field is no longer directly accessible in your code, but that's rarely an issue. However, one problematic place is initializing the backing field to a specific starting value. We can still solve that with an auto-property like this:

```
`public string Name { get; set; } = "Player";`
```

Don't forget the semicolon at the end of the line! It won't compile if you forget it. A version of the **Rectangle** class that uses auto-properties might look like this:

```
`public class Rectangle // Note how short this code got with auto-properties.
{
    public float Width { get; set; }
    public float Height { get; set; }
    public float Area => Width * Height;

    public Rectangle(float width, float height)
    {
        Width = width;`
```