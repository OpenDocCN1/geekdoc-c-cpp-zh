```
```csharp
protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(Color.Black);
    spriteBatch.Begin();

    foreach (Sprite spr in shapes)
    {
        spr.Animate();
        spr.Draw();
    }

    spriteBatch.DrawString(font, "Solid Color Demo",
        new Vector2(0, 0), Color.White);

    spriteBatch.End();
    base.Draw(gameTime);
}
}
```
```

# # Color Cycling

One common color animation involves cycling a color within a range and either going back and forth between two limits or wrapping around in either direction. A base CycleColor class will help us get started and then we can write subclasses from it to do specific color movements. The source code is found in Listing 12.4.

# ## LISTING 12.4 Source Code for the CycleColor Class

```
```csharp
public class CycleColor : Animation
{
    public int red, green, blue, alpha;

    public CycleColor(int red, int green, int blue, int alpha)
        : base()
    {
        this.red = red;
        this.green = green;
        this.blue = blue;
        this.alpha = alpha;
        animating = true;
    }

    public override Color ModifyColor(Color original)
    {
        Color modified = original;

        if (animating)
        {
            int R = original.R + red;
            int G = original.G + green;
            int B = original.B + blue;
            int A = original.A + alpha;
```
```