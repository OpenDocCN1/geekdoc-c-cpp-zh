# Scope and Clarity

This is how most classes begin life, with just some public properties that could have been equally well defined in a struct. In fact, if you just want to create a quick container for a few variables and don't want to deal with a class, go ahead and do it. Structures (defined as struct) can even have constructor methods to initialize their properties, as well as normal methods. But in a struct, there is no scope; everything is public. In contrast, everything in a class is private by default. This would work, for example:

```
struct Sprite
{
    Texture2D image;
    Vector2 position;
    Color color;
}
```

But one limitation with a struct is room for growth; with a class, we can make changes to scope (which means changing whether individual properties and methods are visible outside of the class). At this simplistic level, there's very little difference between a class and a struct. Some programmers differentiate between them by using structs only as property containers, with no methods, reserving methods only for defined classes. It's ultimately up to you!

An OOP (object-oriented programming) “purist” would demand that our image, position, and color properties be defined with private scope, and accessed via property methods. The difference between property variables and property methods is fuzzy in C#, whereas they are very clear-cut in a more highly precise language such as C++. Let’s see what the class will look like when the three variables (image, position, and color) are converted into private properties with public accessor methods.

```
public class Sprite2 //"good" OOP version
{
    Texture2D p_image;
    Vector2 p_position;
    Color p_color;

    public Texture2D p_image
    {
        get { return p_image; }
        set { p_image = value; }
    }
    public Vector2 position
    {
        get { return p_position; }
        set { p_position = value; }
    }
    public Color color
    {
```