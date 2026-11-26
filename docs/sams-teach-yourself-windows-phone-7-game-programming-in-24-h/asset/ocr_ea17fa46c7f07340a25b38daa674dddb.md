```
this.color = p_animation.ModifyColor(this.color);
```

# # Color Animation

Color animation begins with a solid color that can then be transformed by manipulating the color components (red, green, blue, and alpha). We'll see how to write a basic solid-color class to begin experimenting with color animation before getting into color cycling.

# ## Solid Colors

A solid-color “animation” might seem contradictory, but there actually is a very good use for such a thing. Although it is true that a sprite can be drawn in any desired color, that often requires additional global variables because the Sprite class does not keep track of color changes, just the color property. To change the color on the fly while a game is running would require globals to keep track of the colors and a conditional variable used to trigger the color change. We can do this more easily with a subclass of Animation that works with solid colors.

Let’s begin with Listing 12.2, the source code to the new SolidColor class, which inherits from Animation. There’s very little to this class, which makes it a good starting point for our study of color animation coming up.

# ### LISTING 12.2 Source Code for the SolidColor Class

```
public class SolidColor : Animation
{
    public Color color;

    public SolidColor(Color color)
    : base()
    {
        this.color = color;
        animating = true;
    }

    public override Color ModifyColor(Color original)
    {
        return color;
    }
}
```

The Solid Color project is part of the Color Animation Demo solution included with this hour (several projects in the solution share a common content project for convenience). To run this specific project in the solution, right-click the project name