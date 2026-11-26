```
get { return p_color; }
set { p_color = value; }
}
}
```

**By the Way**

In general, I prefer to not hide property variables (such as public Texture2D image in the Sprite class), because it just requires extra code to access the property later. This is, again, a matter of preference, and might be dependent on the coding standards of your team or employer. If it’s up to you, just focus on writing clean, tight code, and don’t worry about making your code “OOP safe” for others.

# # Initializing the Sprite Class with a Constructor

Compared to the original Sprite class defined in Game1.cs, what do you think of the “safe” version (renamed to Sprite2 to avoid confusion)? The three variable names have had “p_” added (to reflect that they are now private in scope), and now in their place are three “properly defined” properties. Each property now has an accessor method (get) and a mutator method (set). If you prefer this more highly structured form of object-oriented C#, I encourage you to continue doing what works best for you. But for the sake of clarity, I will use the original version of Sprite with the simpler public access property variables.

Let’s give the Sprite class more capabilities. Currently, it’s just a container for three variables. A constructor is a method that runs automatically when an object is created at runtime with the new operator, for example:

```
Sprite sun = new Sprite();
```

The term Sprite(), with the parentheses, denotes a method—the default method since it requires no parameters. Here is ours:

```
public class Sprite
{
    public Texture2D image;
    public Vector2 position;
    public Color color;

    public Sprite()
    {
        image = null;
        position = Vector2.Zero;
        color = Color.White;
    }
}
```